
## 모니터링 구성 개요

Helm을 통해 kube-prometheus-stack을 설치하여 Grafana와 Prometheus 기반
모니터링 환경을 구성했습니다. k3s 클러스터의 CPU, 메모리, 네트워크 등
주요 메트릭을 실시간으로 수집하고 시각화합니다.

## 구성 요소

| 컴포넌트 | 역할 | 접근 포트 |
|------|------|------|
| Grafana | 메트릭 시각화 대시보드 | NodePort 30000 |
| Prometheus | 메트릭 수집 및 저장 | ClusterIP 9090 |
| kube-state-metrics | 쿠버네티스 오브젝트 상태 메트릭 수집 | ClusterIP 8080 |
| node-exporter | 노드 시스템 메트릭 수집 | ClusterIP 9100 |

## 설치 방법

kube-prometheus-stack은 Helm 차트를 통해 설치했습니다.
Grafana는 NodePort 30000으로 외부 접근이 가능하며,
Prometheus는 클러스터 내부에서만 접근 가능합니다.

## 메트릭 수집 구조

클러스터 내 각 Pod와 노드의 메트릭을 node-exporter와
kube-state-metrics가 수집하면 Prometheus가 이를 저장하고,
Grafana가 Prometheus를 데이터 소스로 연결하여 대시보드로 시각화합니다.

## 주요 모니터링 항목

Grafana 대시보드를 통해 아래 메트릭을 실시간으로 확인할 수 있습니다.

- CPU / 메모리 사용률
- Pod 상태 및 재시작 횟수
- 네트워크 트래픽
- 노드 디스크 사용량

---
[← 이전: Infra Architecture](https://github.com/kang-4257/kang-inho-practice/wiki/Infra-Architecture) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: DevSecOps Pipeline →](https://github.com/kang-4257/kang-inho-practice/wiki/DevSecOps-Pipeline)