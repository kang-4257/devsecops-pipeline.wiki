
## 파이프라인 개요

GitHub Actions 기반 12단계 CI/CD 파이프라인으로 코드 Push 시
자동으로 빌드, 보안 스캔, AI 분석, 배포까지 전 과정이 진행됩니다.

트리거 조건: main 또는 backup 브랜치에 아래 경로 변경 시 실행
- Dockerfile, requirements.txt
- app/, .github/, deployments/, k3s/
- grafana-svc.yaml, polaris-svc.yaml

## 파이프라인 12단계

| 단계 | 이름 | 설명 |
|------|------|------|
| 1 | Checkout code | 저장소 소스 코드 가져오기 |
| 2 | Login to Docker Hub | Docker Hub 로그인 |
| 3 | Build Docker Image | 도커 이미지 빌드 (latest + SHA 태그) |
| 4 | Run Trivy Scan JSON | json 형식 (vuln/config/secret) |
| 5 | Check Trivy Report | 스캔 결과 확인 |
| 6 | Install Python Dependencies | AI 분석 스크립트 실행을 위한 패키지 설치 |
| 7 | AI Analysis | Gemini/Groq 하이브리드 AI 취약점 분석 |
| 8 | Create Issue | GitHub Issue(AI 보고서) 자동 생성 |
| 9 | Security Gate | Critical 취약점 발견 시 배포 중단 |
| 10 | Push to Docker Hub | 검증된 이미지 Docker Hub 업로드 |
| 11 | Deploy to K3s | k3s 클러스터 자동 배포 |
| 12 | Post Run Trivy Scan | 배포된 이미지 최종 확인용 재스캔 |

## Trivy 스캔 프로세스

Trivy는 json 형식으로 스캔 결과를 출력합니다.
스캔 범위는 OS 패키지, 언어별 라이브러리, 설정 파일(IaC), Secret을 포함하며
AI 분석 스크립트에서 CVE를 파싱하고 AI 보고서 생성에 활용합니다.

## AI 분석 (Gemini/Groq 하이브리드)

Gemini를 1순위로 시도하고 실패 시 Groq으로 자동 전환하는 하이브리드 방식으로
AI 분석 안정성을 확보했습니다.

분석 흐름:
1. trivy-report.json에서 CVE 목록 파싱
2. Critical/High 취약점 상세 내용 추출
3. Gemini AI에 분석 요청 (실패 시 Groq llama-3.3-70b-versatile로 fallback)
4. 분석 결과를 gemini-analysis.txt로 저장
5. GitHub Issue 자동 생성 및 DB 저장

AI 분석 리포트 구성:
- 스캔 현황 요약 (Critical/High/Medium/Low 개수)
- Critical/High 취약점별 원인, 영향도, 조치 방법
- Medium/Low 취약점 대응 Best Practice
- 종합 의견 및 향후 권고사항

## Security Gate 정책

Critical 취약점이 1개 이상 발견되면 배포를 자동으로 중단합니다.
GitHub Issue의 AI 분석 리포트를 확인하고 취약점 수정 후 재푸시해야 배포가 진행됩니다.

| 조건 | 결과 |
|------|------|
| Critical 0개 | 배포 진행 |
| Critical 1개 이상 | 배포 중단 

---
## 트러블슈팅

### 1. Gemini API 모델 교체 반복 → Groq fallback 하이브리드 구조 도입

**문제**
파이프라인 초기 구성 시 Gemini 단일 모델로 AI 분석을 진행했습니다.
모델 버전별로 토큰 한도 초과, API 할당량 제한, 응답 품질 불안정 문제가 반복적으로 발생해
파이프라인 AI 분석 단계가 중단되는 상황이 이어졌습니다.

**원인 규명**
Gemini 모델 버전별 특성 차이와 무료 티어 할당량 제한이 주요 원인이었습니다.
단일 AI 엔진에 의존하는 구조에서는 API 장애나 할당량 초과 시 분석 자체가 불가능했습니다.

**해결**
Gemini를 1순위로 시도하고 실패 시 Groq(llama-3.3-70b-versatile)로 자동 전환하는
하이브리드 fallback 구조로 변경했습니다.
각 모델의 특성에 맞게 프롬프트를 별도로 최적화하여 분석 품질도 함께 개선했습니다.

**재발 방지**
이후 122회 파이프라인 실행에서 AI 분석 단계 실패 0건을 유지했습니다.

---

### 2. Trivy 스캔 결과 텍스트 파싱 → JSON 파싱 전환

**문제**
초기에는 Trivy 스캔 결과를 table 형식(텍스트)으로 출력한 뒤
AI 분석 스크립트에서 텍스트를 파싱해 CVE를 추출했습니다.
텍스트 파싱 방식은 Trivy 출력 형식 변경에 취약하고
심각도별 개수 집계 오류가 발생했습니다.

**원인 규명**
table 형식은 사람이 읽기 위한 포맷으로, 프로그램이 파싱하기에 구조가 불안정합니다.
정규표현식으로 CVE 개수를 집계하면 출력 형식이 조금만 달라져도 오집계가 발생했습니다.

**해결**
Trivy 스캔을 json 형식 단일로 통일하고
AI 분석 스크립트에서 JSON을 직접 파싱해 CVE를 추출하도록 변경했습니다.
스캔 범위도 vuln 전용에서 vuln, config, secret 전범위로 확장했습니다.

**재발 방지**
JSON 구조 기반 파싱으로 CVE 개수 집계 정확도가 향상됐으며
스캔 결과 형식 변경에도 안정적으로 동작합니다.

---

### 3. PostgreSQL NodePort 외부 노출 → ClusterIP 전환

**문제**
초기 설정에서 PostgreSQL 서비스를 NodePort(30432)로 구성해
외부에서 DB에 직접 접근 가능한 보안 취약점이 존재했습니다.

**원인 규명**
개발 초기 테스트 편의를 위해 NodePort로 설정했으나
운영 환경에서 DB 포트가 외부에 노출되면 무차별 대입 공격이나
직접 쿼리 시도에 취약해집니다.

**해결**
PostgreSQL 서비스 타입을 ClusterIP로 변경해
클러스터 내부에서만 접근 가능하도록 수정했습니다.
추가로 NetworkPolicy를 적용해 web 네임스페이스의 FastAPI Pod만
PostgreSQL 5432 포트에 접근하도록 명시적으로 제한했습니다.

**재발 방지**
DB는 ClusterIP + NetworkPolicy 이중 차단 구조로 외부 접근을 완전히 차단했습니다.

---

[← 이전: 모니터링](모니터링) | [목록](Home) | [다음: 보안 →](보안)