
## 기술 스택 선택 근거

### 컨테이너 오케스트레이션

| 항목 | k3s | k8s | Docker Swarm |
|------|------|------|------|
| 리소스 사용량 | 낮음 | 높음 | 낮음 |
| 설치 난이도 | 쉬움 | 어려움 | 쉬움 |
| 기능 완성도 | 높음 | 높음 | 낮음 |
| 단일 노드 지원 | O | O | O |
| kubectl 호환 | O | O | X |

k3s는 k8s와 동일한 API를 제공하면서 리소스 사용량이 적어 단일 VM 환경에서 운영하기 적합합니다. Docker Swarm은 설치가 간편하지만 기능이 제한적이고, 순수 k8s는 단일 노드 실습 환경에서 운영하기에 리소스 부담이 크기 때문에 k3s를 선택했습니다. 본 프로젝트는 DevSecOps 파이프라인 구축 및 검증이 주 목적으로, 추가 VM 자원 확보 없이 단일 노드 환경에서 진행했습니다.

---

### 웹 프레임워크

| 항목 | FastAPI | Django | Flask |
|------|------|------|------|
| 성능 | 높음 | 중간 | 중간 |
| 학습 난이도 | 낮음 | 높음 | 낮음 |
| 비동기 지원 | O | 부분 | X |
| 자동 API 문서 | O | X | X |
| ORM 내장 | X | O | X |

FastAPI는 비동기 처리를 기본으로 지원하고 Swagger UI 기반 자동 API 문서를 제공합니다. Django는 기능이 풍부하지만 학습 난이도가 높고 구조가 무거우며, Flask는 가볍지만 비동기 처리가 기본 지원되지 않습니다. Python 기반 경량 프레임워크 중 성능과 개발 편의성을 모두 갖춘 FastAPI를 선택했습니다.

---

### 보안 스캔 도구

| 항목 | Trivy | Snyk | Grype |
|------|------|------|------|
| 오픈소스 | O | 부분 | O |
| GitHub Actions 연동 | O | O | O |
| 스캔 범위 | OS/라이브러리/IaC/Secret | OS/라이브러리 | OS/라이브러리 |
| 설치 난이도 | 쉬움 | 쉬움 | 쉬움 |
| 무료 사용 | O | 제한적 | O |

Trivy는 완전 오픈소스로 무료 사용이 가능하며 컨테이너 이미지, IaC 설정 파일, Secret까지 스캔 범위가 넓습니다. Snyk은 무료 사용에 제한이 있고, Grype는 오픈소스이지만 스캔 범위가 Trivy에 비해 좁습니다. GitHub Actions 공식 액션을 제공하고 스캔 범위가 넓은 Trivy를 선택했습니다.

---

### 데이터베이스

| 항목 | PostgreSQL | MySQL | MongoDB |
|------|------|------|------|
| 데이터 구조 | 관계형 | 관계형 | 비관계형 |
| JSON 지원 | O | 부분 | O |
| 트랜잭션 | O | O | 부분 |
| SQLAlchemy 호환 | O | O | X |
| 복잡한 쿼리 | 높음 | 중간 | 낮음 |

PostgreSQL은 관계형 데이터베이스로 트랜잭션 처리와 복잡한 쿼리에 강점이 있습니다. MongoDB는 비관계형 구조로 사용자, 게시글 간 관계 정의가 불편하고, MySQL은 PostgreSQL에 비해 복잡한 쿼리 처리 성능이 낮습니다. SQLAlchemy와의 호환성과 관계형 데이터 구조에 적합한 PostgreSQL을 선택했습니다.

## 전체 앱 구조 설명

본 애플리케이션은 FastAPI 기반의 서버 사이드 렌더링(SSR) 방식으로 구성되어 있습니다.
Jinja2 템플릿 엔진을 통해 HTML을 렌더링하며, 별도의 프론트엔드 프레임워크 없이
Python 백엔드에서 모든 요청을 처리합니다.

### 요청 처리 흐름

사용자 요청 → FastAPI 라우터 → 세션 인증 확인 → DB 조회(SQLAlchemy) → Jinja2 템플릿 렌더링 → 응답 반환

### 사용자 권한 구조

| 권한 | 접근 가능 페이지 |
|------|------|
| 비로그인 | 로그인, 회원가입 |
| 일반 사용자 | 게시글 목록, 작성, 수정, 삭제, 내 게시글, 댓글 작성/수정/삭제 |
| 관리자 | 전체 사용자 관리, 전체 게시글 관리, Trivy 스캔 이력, 대시보드, 댓글 삭제 |

## 주요 컴포넌트 설명

| 컴포넌트 | 설명 |
|------|------|
| main.py | 애플리케이션 진입점. 라우터, DB 모델, 인증 로직 포함 |
| SessionMiddleware | 세션 기반 사용자 인증 처리 |
| SQLAlchemy ORM | DB 모델 정의 및 쿼리 처리 |
| Jinja2 Templates | 서버 사이드 HTML 렌더링 |
| CryptContext(bcrypt) | 비밀번호 해시 암호화 |
| Gemini AI Client | 취약점 분석 연동 |

## 디렉터리 구조
```meramid
kang-inho/
├── .github/
│   ├── scripts/          # AI 분석 스크립트
│   └── workflows/        # GitHub Actions 파이프라인
├── app/
│   ├── main.py           # FastAPI 애플리케이션 메인
│   ├── static/           # CSS, JS 정적 파일
│   └── templates/        # Jinja2 HTML 템플릿
│       └── admin/        # 관리자 페이지 템플릿
├── deployments/          # k3s 배포 매니페스트
│   ├── web.yaml          # FastAPI Deployment, Service
│   ├── hpa.yaml          # HPA 설정
│   ├── db-policy.yaml    # NetworkPolicy 설정
│   └── rbac-restrict.yaml # RBAC 설정
├── k3s/
│   └── db/               # PostgreSQL 배포 설정
│       ├── postgres-deploy.yaml  # PostgreSQL Deployment, Service
│       └── storage.yaml          # PV, PVC 설정
├── Dockerfile            # 컨테이너 이미지 빌드
├── grafana-svc.yaml      # Grafana NodePort 설정
├── polaris-svc.yaml      # Polaris NodePort 설정
└── requirements.txt      # Python 의존성 목록
```

---
[← 이전: API](https://github.com/kang-4257/kang-inho-practice/wiki/API) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: ERD →](https://github.com/kang-4257/kang-inho-practice/wiki/ERD)