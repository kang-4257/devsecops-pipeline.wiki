## Security Gate 작동 검증

[#security-gate-작동-검증](#security-gate-작동-검증)

일반적인 운영 환경에서는 베이스 이미지와 의존성을 최신 상태로 유지하고
있어 Critical 등급 취약점이 발견되지 않습니다. 하지만 Security Gate가
실제로 Critical 취약점 발견 시 배포를 차단하는 기능까지 정상 작동하는지는
별도로 확인된 적이 없었기 때문에, 베이스 이미지 버전을 의도적으로 낮춰
Critical 취약점이 발생하는 상황을 재현하여 직접 검증을 진행했습니다.

### 검증 목적

[#검증-목적](#검증-목적)

Trivy 스캔에서 Critical 등급 취약점이 발견되면 파이프라인이 Docker Hub Push와
k3s 배포를 실제로 차단하는지 확인합니다.

### 검증 방법

[#검증-방법](#검증-방법)

테스트 브랜치(`test-vuln-gate-practice`)를 별도로 생성하여 의도적으로 취약한
환경을 구성했습니다.

```dockerfile
# Before
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --only-upgrade libc6 \
    && rm -rf /var/lib/apt/lists/*

# After (테스트용)
FROM python:3.9-slim
# glibc 업그레이드 라인 제거
```

베이스 이미지를 이전 버전으로 낮추고, 기존에 적용되어 있던 glibc 보안 패치
구문을 제거하여 Critical 등급 취약점이 노출되도록 유도했습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c13e8ec3-3808-4345-826c-1186625da06b" />

### 검증 결과

[#검증-결과](#검증-결과)

<img width="600" alt="image" src="https://github.com/user-attachments/assets/70e47846-cc05-4ba0-a009-a11734c05c4c" />


Trivy 스캔에서 Critical 취약점 5건이 탐지되었습니다.

| CVE | 패키지 | Installed Version | Fixed Version |
|---|---|---|---|
| CVE-2026-31789 | libssl3t64 | 3.5.1-1+deb13u1 | 3.5.5-1~deb13u2 |
| CVE-2026-31789 | openssl | 3.5.1-1+deb13u1 | 3.5.5-1~deb13u2 |
| CVE-2026-31789 | openssl-provider-legacy | 3.5.1-1+deb13u1 | 3.5.5-1~deb13u2 |
| CVE-2026-42496 | perl-base | 5.40.1-6 | 없음 (미배포) |
| CVE-2026-8376 | perl-base | 5.40.1-6 | 없음 (미배포) |

<img width="600" height="466" alt="image" src="https://github.com/user-attachments/assets/050c47ca-8daa-4e80-9c9c-fbab85cdfe72" />

5건 중 CVE-2026-31789(OpenSSL 계열 3개 패키지)는 이미 공식 패치 버전이
배포된 상태였고, CVE-2026-42496과 CVE-2026-8376(perl-base)은 아직 패치
버전이 배포되지 않은 상태였습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3fe62c04-960a-47ad-8c4c-8375ed93c0d0" />

Security Gate가 exit code 1로 종료되면서, 이후 단계인 Push to Docker Hub와
Deploy to K3s는 실행되지 않고 정상적으로 스킵되었습니다. 패치가 이미 배포된
취약점뿐 아니라, 아직 공식 패치가 나오지 않은 취약점까지 포함되어 있었다는
점에서 자동 차단 게이트의 역할이 더욱 중요함을 확인할 수 있었습니다.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/2266ae68-24ea-4cfb-b2ef-abed971e9035" />

실제로 Docker Hub 레포지토리를 확인한 결과, 이번 테스트 커밋에 해당하는
이미지 태그는 존재하지 않았습니다. 이는 Push to Docker Hub 단계가
Security Gate에 의해 실제로 실행되지 않았음을 외부 시스템 기준으로도
재확인한 결과입니다.

### 결론

[#결론-1](#결론-1)

Critical 취약점이 발견되면 Security Gate가 의도한 대로 배포 파이프라인을
차단하는 것을 실제 테스트를 통해 검증했습니다. 설계 단계에서 의도했던
보안 정책이 실제 환경에서도 동일하게 작동함을 확인했습니다.