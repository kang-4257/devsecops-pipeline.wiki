
## 인프라 전체 구성 설명

본 프로젝트는 단일 노드 k3s 클러스터 위에 4개의 네임스페이스로 서비스를 분리하여 운영합니다.
GitHub Actions 파이프라인을 통해 코드 변경 시 자동으로 빌드, 보안 스캔, 배포가 진행됩니다.

## k3s 클러스터 구성

| 구분 | 내용 |
|------|------|
| 클러스터 유형 | 단일 마스터 노드 |
| 쿠버네티스 배포판 | k3s |
| 컨테이너 런타임 | containerd |
| 서비스 노출 방식 | NodePort |

## 네임스페이스 구성

| 네임스페이스 | 역할 | 주요 리소스 |
|------|------|------|
| web | FastAPI 애플리케이션 | Deployment, Service, HPA |
| db | PostgreSQL 데이터베이스 | Deployment, Service, PVC |
| monitoring | 모니터링 | Grafana, Prometheus, AlertManager |
| polaris | 쿠버네티스 구성 감사 | Polaris Dashboard |

## 네임스페이스 분리 전략

애플리케이션, 데이터베이스, 모니터링, 보안 감사를 각각 별도 네임스페이스로 분리하여 운영합니다.
네임스페이스 간 불필요한 트래픽을 NetworkPolicy로 차단하고, web 네임스페이스의 FastAPI Pod만
db 네임스페이스의 PostgreSQL에 접근할 수 있도록 제한합니다.

## 포트 구성

| 서비스 | 내부 포트 | 외부 NodePort |
|------|------|------|
| FastAPI | 8000 | 30080 |
| Grafana | 80 | 30000 |
| Polaris | 80 | 30081 |

## NetworkPolicy / RBAC

NetworkPolicy와 RBAC 상세 설정 내용은 [Security](Security) 탭을 참고하세요.

## 다이어그램
```mermaid
graph TD
    User[사용자] -->|NodePort 30080| Web
    Admin[관리자] -->|NodePort 30000| Monitor
    Admin -->|NodePort 30081| Polaris

    subgraph k3s 클러스터
        subgraph web 네임스페이스
            Web[FastAPI Pod x2~10]
            HPA[HPA<br/>min2 / max10]
        end
        subgraph db 네임스페이스
            DB[PostgreSQL Pod]
            PVC[PVC<br/>1Gi]
        end
        subgraph monitoring 네임스페이스
            Monitor[Grafana]
            Prometheus[Prometheus]
        end
        subgraph polaris 네임스페이스
            Polaris[Polaris Dashboard]
        end
    end

    Web -->|NetworkPolicy<br/>5432| DB
    DB --- PVC
    Web -->|메트릭| Prometheus
    Prometheus --- Monitor
```

---
[← 이전: ERD](https://github.com/kang-4257/kang-inho-practice/wiki/ERD) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Monitoring →](https://github.com/kang-4257/kang-inho-practice/wiki/Monitoring)