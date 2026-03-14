
## 개요

Locust를 활용하여 단계별 동시 사용자 부하 테스트를 진행했습니다.
HPA 적용 및 DB 커넥션 풀 증가 전후로 성능 변화를 비교 분석했습니다.

## 테스트 환경

| 항목 | 내용 |
|------|------|
| 도구 | Locust |
| 대상 | http://localhost:30080 |
| 테스트 구간 | 100명 / 1000명 / 5000명 |
| 환경 | 단일 노드 k3s 클러스터 |

## 테스트 시나리오

로그인 → 게시글 목록 조회 → 게시글 작성 순서로 사용자 행동을 시뮬레이션했습니다.

## 개선 내용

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

## 개선 전 결과

| 동시 사용자 | 실패율 | RPS | 최대 응답시간 | 주요 에러 |
|------|------|------|------|------|
| 100명 | 73% | 0.6 | 92초 | DB 커넥션 고갈 |
| 1000명 | 100% | 1.48 | 190초 | 연결 거부 |
| 5000명 | 100% | 2.89 | 97초 | 연결 거부 폭발 |

## 개선 후 결과

| 동시 사용자 | 실패율 | RPS | 최대 응답시간 |
|------|------|------|------|
| 100명 | 16% | 15.4 (25배↑) | 112초 |
| 1000명 | 99% | 112.4 (75배↑) | 69초 |
| 5000명 | 100% | 153 (53배↑) | 87초 |

## 분석

100명 구간에서 실패율이 73% → 16%로 크게 개선됐습니다.
잔여 실패 원인은 DB 커넥션 고갈에서 404 Not Found로 변경되어
서버 안정성 자체는 개선됐으나 테스트 스크립트 한계로 일부 실패가 남았습니다.

1000명, 5000명 구간에서는 RPS가 대폭 향상됐으나 단일 노드 k3s 환경의
물리적 한계로 높은 실패율이 유지됐습니다.

## 회고

### 잘한 점
- HPA와 DB 커넥션 풀 개선으로 RPS 최대 75배 향상
- 개선 전후 비교를 통해 병목 지점 파악 및 검증

### 개선사항
- 부하 테스트 구간을 100/1000/5000명으로 설정하여 점진적 임계점 파악이 미흡했습니다. 10명, 50명, 200명 등 세밀한 구간 설정이 필요합니다.
- 단일 노드 환경 한계 극복을 위해 멀티 노드 클러스터 구성이 필요합니다.
- Redis 캐싱 도입으로 DB 부하 분산이 필요합니다.
- bcrypt 비동기 처리로 로그인 성능 개선이 필요합니다.
- Nginx Ingress 도입으로 로드밸런싱 개선이 필요합니다.

### 단일 노드 환경으로 진행한 이유
본 프로젝트는 DevSecOps 파이프라인 구축 및 검증이 주 목적으로,
추가 VM 자원 확보 없이 단일 노드 환경에서 진행했습니다.
멀티 노드 구성보다 파이프라인 자동화, 보안 스캔, AI 분석 연동에
집중하는 것이 실습 목적에 부합하다고 판단했습니다.

---
[← 이전: Attack & Failure Scenario Test](https://github.com/kang-4257/kang-inho-practice/wiki/Attack-&-Failure-Scenario-Test) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Vulnerability Fix History →](https://github.com/kang-4257/kang-inho-practice/wiki/Vulnerability-Fix-History)