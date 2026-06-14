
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
[← 이전: Monitoring](https://github.com/kang-4257/kang-inho-practice/wiki/Monitoring) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Security →](https://github.com/kang-4257/kang-inho-practice/wiki/Security)