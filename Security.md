
## 보안 구성 개요

컨테이너, 네트워크, 접근 제어 세 가지 영역에서 보안을 구성했습니다.

## 컨테이너 보안 (securityContext)

web.yaml에 securityContext를 설정하여 컨테이너 실행 환경을 제한했습니다.

| 설정 | 값 | 설명 |
|------|------|------|
| allowPrivilegeEscalation | false | 컨테이너 내부에서 권한 상승 차단 |
| runAsNonRoot | true | root 계정으로 실행 금지 |
| runAsUser | 1000 | UID 1000 일반 사용자로 실행 |
| capabilities.drop | ALL | 모든 Linux 커널 권한 제거 |

## 시크릿 관리

민감한 정보는 환경변수로 직접 노출하지 않고 쿠버네티스 Secret을 통해 주입합니다.

| 시크릿 | 포함 정보 |
|------|------|
| fastapi-db-secret | DB 비밀번호 |
| web-secret | Gemini API Key, 세션 Secret Key |

## 네트워크 정책 (NetworkPolicy)

db 네임스페이스의 PostgreSQL Pod에 대한 접근을 web 네임스페이스의
FastAPI Pod만 허용하도록 Ingress 정책을 설정했습니다.
```yaml
# db-policy.yaml
ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: web
      podSelector:
        matchLabels:
          app: fastapi
    ports:
    - protocol: TCP
      port: 5432
```

이 설정으로 monitoring, polaris 네임스페이스 등 다른 네임스페이스에서
PostgreSQL로의 직접 접근을 차단합니다.

## RBAC 설정

default 네임스페이스의 기본 ServiceAccount에 빈 Role을 바인딩하여
불필요한 클러스터 리소스 접근을 차단했습니다.
```yaml
# rbac-restrict.yaml
rules: []  # 아무 권한도 부여하지 않음
```

## 리소스 제한 (Resource Limits)

Pod가 노드 자원을 과도하게 점유하지 않도록 CPU, 메모리 제한을 설정했습니다.

| 구분 | CPU | Memory |
|------|------|------|
| requests | 100m | 128Mi |
| limits | 200m | 256Mi |

## Polaris 보안 감사

Polaris를 통해 쿠버네티스 배포 구성의 보안 정책 준수 여부를 감사합니다.
securityContext 설정, 리소스 제한, readinessProbe 등 30여 가지 항목을
자동으로 검사하고 대시보드에서 결과를 확인할 수 있습니다.

---
[← 이전: DevSecOps Pipeline](https://github.com/kang-4257/kang-inho-practice/wiki/DevSecOps-Pipeline) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Attack & Failure Scenario Test →](https://github.com/kang-4257/kang-inho-practice/wiki/Attack-&-Failure-Scenario-Test)