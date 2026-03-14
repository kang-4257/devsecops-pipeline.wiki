
## 프로젝트 개요

FastAPI 게시판 애플리케이션을 k3s 쿠버네티스 클러스터에 배포하고, GitHub Actions 기반 12단계 파이프라인으로 빌드, 보안 스캔, AI 분석, 자동 배포를 통합한 DevSecOps 시스템입니다.

- 개발 기간: 2026.02.26 ~ 2026.03.12
- 개발 환경: Ubuntu 22.04, k3s, Docker

## 목차

| 문서 | 설명 |
|------|------|
| [API](API) | API 엔드포인트 목록 및 요청/응답 형식 |
| [Application Architecture](Application-Architecture) | 기술 스택 선택 근거 및 앱 구조 설명 |
| [ERD](ERD) | DB 스키마 및 테이블 관계 설명 |
| [Infra Architecture](Infra-Architecture) | 인프라 전체 구성 및 k3s 클러스터 설명 |
| [Monitoring](Monitoring) | Grafana / Prometheus 모니터링 구성 |
| [DevSecOps Pipeline](DevSecOps-Pipeline) | GitHub Actions 파이프라인 13단계 설명 |
| [Security](Security) | 보안 구성 및 공격/장애 시나리오 테스트 |
| [Performance Test](Performance-Test) | 부하 테스트 계획, 진행, 결과 및 회고 |
| [Vulnerability Fix History](Vulnerability-Fix-History) | AI 보고서 기반 취약점 수정 이력 |

## 개발 기간 및 마일스톤

| 마일스톤 | 내용 | 기간 |
|------|------|------|
| 마일스톤 1 | 개발 환경 구성 및 애플리케이션 컨테이너화 | 02.26 ~ 03.02 |
| 마일스톤 2 | CI/CD 파이프라인 구축 및 자동 배포 | 03.03 ~ 03.06 |
| 마일스톤 3 | 보안 검증 및 취약점 개선 | 03.07 ~ 03.10 |
| 마일스톤 4 | 성능 테스트 및 프로젝트 문서화 | 03.11 ~ 03.12 |

---
[목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: API →](https://github.com/kang-4257/kang-inho-practice/wiki/API)
