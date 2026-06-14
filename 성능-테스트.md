## 개요

HPA와 DB 커넥션 풀 튜닝 적용 후 실제 서비스 운영 관점에서 시스템이 어느 수준의 부하를 안정적으로 처리할 수 있는지 검증했습니다. Locust를 활용해 점진적으로 동시 사용자 수를 늘려가며 성능 임계점을 측정했습니다.

## 테스트 환경

| 항목 | 내용 |
| ---- | ---- |
| 도구 | Locust 2.43.3 |
| 대상 | http://localhost:30080 |
| 테스트 구간 | 10명 / 30명 / 50명 / 100명 / 150명 / 200명 |
| 환경 | 단일 노드 k3s 클러스터 |
| 실행 시간 | 구간별 60초 |

## 테스트 시나리오

로그인 → 게시글 목록 조회 → 게시글 상세 조회 → 게시글 작성 순서로 실제 사용자 행동을 시뮬레이션했습니다.

| 작업 | 가중치 | 설명 |
| ---- | ------ | ---- |
| GET /main | 3 | 게시글 목록 조회 |
| GET /post/{id} | 2 | 게시글 상세 조회 (DB 253건 중 랜덤) |
| POST /write | 1 | 게시글 작성 |

테스트 스크립트는 `performance-test/locust-test.py`에서 확인할 수 있습니다.

## 테스트 결과

| 동시 사용자 | RPS | 중앙값 응답시간 | 평균 응답시간 | 실패율 |
| ---------- | --- | -------------- | ------------ | ------ |
| 10명 | 5.17 | 13ms | 198ms | 0.66% |
| 30명 | 15.26 | 9ms | 231ms | 1.67% |
| 50명 | 24.92 | 18ms | 233ms | 1.91% |
| 100명 | 47.49 | 22ms | 334ms | 2.01% |
| 150명 | 69.86 | 25ms | 253ms | 2.55% |
| 200명 | 86.59 | 72ms | 304ms | 3.02% |

CSV 원본 데이터는 `performance-test/` 디렉터리에서 확인할 수 있습니다.

## 실패 원인 분석

실패의 대부분은 서버 한계가 아닌 로그인 Rate Limit 정책에 의한 것입니다.

| 에러 | 원인 | 서버 한계 여부 |
| ---- | ---- | ------------- |
| POST /login 429 | slowapi Rate Limit (5회/분) 정상 동작 | X (보안 정책) |
| GET /post/{id} 404 | 존재하지 않는 게시글 ID 요청 | X (테스트 특성) |

200명 동시 접속 기준 실제 서비스 로직 에러는 0건이며, 네트워크 패킷 드롭도 0건으로 확인됐습니다.

## 적용된 개선 사항

### 1. DB 커넥션 풀 증가

```python
# Before
engine = create_engine(DB_URL)

# After
engine = create_engine(
    DB_URL,
    pool_size=20,
    max_overflow=40,
    pool_timeout=30,
    pool_recycle=1800
)
```

### 2. HPA 적용

```yaml
# hpa.yaml
minReplicas: 2
maxReplicas: 10
targetCPUUtilizationPercentage: 50
```

CPU 사용률이 50%를 초과하면 Pod를 자동으로 최대 10개까지 증설합니다.

## 모니터링 (Grafana)

부하 테스트 진행 중 Grafana에서 확인한 web 네임스페이스 리소스 현황입니다.

<img width="900" alt="그라파나 1" src="https://github.com/user-attachments/assets/b226ff33-c161-435a-971f-942cb7121046" />
<img width="900" alt="그라파나 2" src="https://github.com/user-attachments/assets/9da1d8c6-4a53-4bd5-8482-13c6707e2034" />
<img width="900" alt="그라파나 3" src="https://github.com/user-attachments/assets/17f61fbd-df0e-495a-af7d-1a5e4936e464" />
<img width="900" alt="그라파나 4" src="https://github.com/user-attachments/assets/98dcab47-a855-4ba5-8c33-ffa85cdde68f" />


## 분석

200명까지 RPS가 지속적으로 증가(5.17 → 86.59)하고 중앙값 응답시간도 72ms 이내로 유지되어 단일 노드 k3s 환경에서 안정적인 처리 능력을 확인했습니다.
HPA가 CPU 50% 초과 시 Pod를 자동 증설(min 2 / max 10)하고, DB 커넥션 풀(pool_size=20, max_overflow=40) 튜닝으로 DB 병목을 해소한 결과입니다.

## 회고

### 잘한 점

- 점진적 구간 설정(10 → 200명)으로 실제 임계점 파악
- Rate Limit, 패킷 드롭 등 에러 원인을 정확히 분리해서 분석
- HPA와 DB 커넥션 풀 개선 효과를 수치로 검증

### 개선사항

- 단일 노드 환경 한계 극복을 위해 멀티 노드 클러스터 구성이 필요합니다.
- Redis 캐싱 도입으로 DB 부하 분산이 필요합니다.
- bcrypt 비동기 처리로 로그인 성능 개선이 필요합니다.
- Nginx Ingress 도입으로 로드밸런싱 개선이 필요합니다.

### 단일 노드 환경으로 진행한 이유

본 프로젝트는 DevSecOps 파이프라인 구축 및 검증이 주 목적으로,
추가 VM 자원 확보 없이 단일 노드 환경에서 진행했습니다.
멀티 노드 구성보다 파이프라인 자동화, 보안 스캔, AI 분석 연동에
집중하는 것이 부합하다고 판단했습니다.

---

[← 이전: Attack & Failure Scenario Test](https://github.com/kang-4257/kang-inho-practice/wiki/Attack-&-Failure-Scenario-Test) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Vulnerability Fix History →](https://github.com/kang-4257/kang-inho-practice/wiki/Vulnerability-Fix-History)