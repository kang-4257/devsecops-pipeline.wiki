# 장애 시나리오 테스트

## 1. Pod 강제 종료 → 자동 복구 (고가용성 검증)

레플리카 2개 설정의 실효성을 직접 증명하여 무중단 서비스를 눈으로 확인하는 시나리오입니다.

### STEP 1. 테스트 전 정상 상태 확인

테스트 시작 전 Web 네임스페이스의 FastAPI Pod 2개가 정상 Running 상태임을 확인합니다.

<img width="580" alt="image" src="https://github.com/user-attachments/assets/ae6dcd01-ce11-4ce7-8a9d-781e96035524" />

### STEP 2. Pod 하나 강제 종료

Pod 강제 종료 후 즉시 새로운 Pod가 자동 생성됩니다. Kubernetes ReplicaSet이 목표 replica 수(2개)를 유지하기 위해 자동 복구합니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/271b5291-3767-4bd2-9c78-aa6c30f562ea" />

### STEP 3. 최종 상태 확인

Pod 삭제 후 자동 복구 완료 - 새로운 Pod(j5x98)가 생성되어 replica 2개 정상 유지. replica 2개 구성으로 한 Pod 장애 시에도 나머지 Pod가 트래픽을 처리하여 서비스 무중단 운영을 확인합니다.

<img width="580" alt="image" src="https://github.com/user-attachments/assets/a357ec62-2659-4589-b153-d85aa2d6df97" />

## 2. DB 연결 장애 → 애플리케이션 에러 처리 확인

DB 다운 시 애플리케이션이 어떻게 반응하는지 확인하고, 복구 후 정상화되는 과정을 확인합니다.

### STEP 1. 테스트 전 정상 상태 확인

테스트 시작 전 DB 네임스페이스의 PostgreSQL Pod가 정상 Running 상태임을 확인합니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/f6f810a3-bdbf-46c8-ab6d-252472ba5642" />

### STEP 2. DB Pod 강제 종료

DB deployment replica를 0으로 설정하여 DB 연결 장애 상황을 재현합니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/94259b65-c35c-406c-ab7a-cecd10a07e0e" />

### STEP 3. 웹 브라우저에서 접속 시도

DB 연결 장애 시 Internal Server Error가 반환됩니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/90d534c3-52bb-46c9-8076-9c6bffc65315" />

### STEP 4. DB 복구

DB replica를 1로 복구 후 Pod Running 상태를 확인합니다. 서비스가 정상화됩니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/343710a7-32e6-4c0b-8bde-005927f08c54" />

## 3. SQL Injection 시도

로그인 창에서 `' OR '1'='1` 입력하여 차단을 확인합니다. FastAPI + SQLAlchemy ORM이 기본적으로 막아주는 것을 증명합니다.

### STEP 1. 브라우저에서 SQL Injection 입력

SQL Injection의 대표 패턴인 `' OR '1'='1`을 아이디란에 입력합니다. Raw SQL 환경이라면 WHERE 조건을 항상 참으로 만들어 인증을 우회할 수 있는 공격입니다.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c73bc641-e19d-4ea8-b973-47a7b19a6fa6" />

서버 오류(500) 없이 "아이디 또는 비밀번호가 틀렸습니다." 메시지가 반환됩니다. SQLAlchemy ORM의 파라미터 바인딩으로 인해 입력값이 SQL 구문이 아닌 단순 문자열로 처리되어 공격이 차단됩니다.

<img width="650" alt="image" src="https://github.com/user-attachments/assets/934978f7-35af-41ce-82aa-a57c5c1a4d2b" />

### STEP 2. 서버 로그 확인

두 Pod 로그에서 POST /login 요청을 확인합니다. SQL Injection 시도는 303 See Other로 리다이렉트 처리되어 인증 우회 없이 차단됩니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/93fd66e9-fbdf-4b08-88d6-f5d9bf692b9e" />

500 에러 상세 확인 결과 `psycopg2.OperationalError: server closed the connection unexpectedly`가 출력됩니다. 시나리오 2의 DB 연결 장애 당시 발생한 에러로, SQL Injection과 무관합니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/497b1b51-0389-4f48-8e4d-090f82a06df3" />

# 공격 시나리오 테스트

## 1. XSS 시도

게시글 작성에서 `<script>alert('XSS')</script>` 입력하여 Jinja2 자동 이스케이프로 차단되는 것을 확인합니다.

### STEP 1. 브라우저에서 XSS 입력

게시글 제목에 XSS 공격 패턴 `<script>alert('XSS')</script>`를 삽입합니다. 브라우저에서 스크립트가 실행될 경우 alert 팝업이 뜨며 공격 성공을 의미합니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/de9e27dd-de3c-4c59-9162-6766d736ed4d" />

스크립트 실행 없이 텍스트 그대로 화면에 출력되어 공격이 차단됩니다. Jinja2 템플릿 엔진의 자동 HTML 이스케이프가 `<script>` 태그를 `&lt;script&gt;`로 변환하여 브라우저가 HTML 태그가 아닌 일반 문자열로 인식합니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/9ea92d55-58c2-41b1-b68b-4161617805f8" />

서버 응답 HTML에서 `&lt;script&gt;alert(&#39;XSS&#39;)&lt;/script&gt;`를 확인합니다. Jinja2 autoescape가 `<` → `&lt;`, `'` → `&#39;`로 변환하여 스크립트 실행을 차단합니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/5147d099-83a5-4d47-ac52-0d597ddc7bb3" />

게시글 상세 화면에서 alert 팝업이 실행되지 않습니다. `<script>` 태그가 텍스트로 렌더링되어 공격이 차단됩니다.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/4597a263-2bd3-4ea9-9751-5676cc3c3ab0" />

## 2. Brute Force 로그인 공격

### STEP 1. Rate Limiting 적용 코드 확인

slowapi Rate Limiting 적용 코드. 로그인 엔드포인트에 5회/1분 제한을 설정하여 Brute Force 공격을 차단합니다.

<img width="280" height="47" alt="image" src="https://github.com/user-attachments/assets/cd976524-957c-4dc3-bc31-0da1139ab51b" />

<img width="140" height="62" alt="image" src="https://github.com/user-attachments/assets/c8470555-9532-4e6e-8413-94e99c8d699f" />


### STEP 2. Brute Force 공격 실행(20회 반복)

Rate Limiting 적용 후 동일하게 20회 반복 로그인 시도. 10번째 요청부터 429 Too Many Requests가 반환됩니다.

<img width="500" height="284" alt="image" src="https://github.com/user-attachments/assets/67a4a7f3-2764-493b-a713-2a0cf4c986e8" />

Pod가 2개 운영 중이라 요청이 분산되어 카운트가 Pod별로 독립적으로 집계됩니다. 429 응답이 반환되는 것으로 Rate Limiting이 정상 동작함을 확인합니다.


### STEP 3. 브라우저 확인

5회 초과 시 {"error":"Rate limit exceeded: 5 per 1 minute"} 반환. 1분 후 재시도 가능하며 Brute Force 공격이 차단됩니다.

<img width="350" height="217" alt="image" src="https://github.com/user-attachments/assets/08e68e65-2d72-4cee-bcaf-39b3cd9f8ce5" />

### STEP 4. 서버 로그 확인

서버 로그에서 429 응답 확인. Rate Limiting이 정상 동작하여 반복 로그인 시도가 차단됩니다.

<img width="380" height="377" alt="image" src="https://github.com/user-attachments/assets/cc9ef41b-f423-4223-bd11-54970b784c34" />

---
[← 이전: Security](https://github.com/kang-4257/kang-inho-practice/wiki/Security) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Performance Test →](https://github.com/kang-4257/kang-inho-practice/wiki/Performance-Test)