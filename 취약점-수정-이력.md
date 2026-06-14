## AI 보고서 기반 취약점 수정 이력

GitHub Actions 파이프라인에서 Trivy가 Docker 이미지를 스캔하고 Gemini AI가 분석한
보고서를 기반으로 실제 취약점 수정을 시도했습니다.

스캔 결과 요약:
- Critical: 0개
- High: 3개 (CVE-2026-0861, CVE-2026-23949, CVE-2026-24049)
- Medium: 5개 / Low: 28개

### CVE-2026-0861 | glibc 정수 오버플로우 취약점

glibc의 메모리 정렬 함수에 과도한 값을 전달할 경우 정수 오버플로우가 발생하여
서비스 거부(DoS) 또는 임의 코드 실행으로 이어질 수 있는 취약점입니다.

AI 보고서 권고에 따라 Dockerfile에 glibc 업데이트 구문을 추가했습니다.
```dockerfile
# After
RUN apt-get update && apt-get install -y --only-upgrade libc6 \
    && rm -rf /var/lib/apt/lists/*
```

업그레이드 시도 후에도 버전이 동일했습니다. Debian 13 공식 저장소에 패치 버전이
아직 배포되지 않은 상태로, 저장소에 패치가 올라오면 즉시 적용 가능한 구조는
갖춰진 상태입니다.

### CVE-2026-23949 | jaraco.context Zip Slip 취약점

압축 파일 해제 시 경로 검증 미흡으로 인해 의도하지 않은 디렉터리에 파일을
생성하거나 덮어쓸 수 있는 취약점입니다.

컨테이너에 jaraco.context가 설치되어 있지 않아 수정 대상이 아닙니다.
Trivy가 탐지한 것은 google-genai의 간접 의존성 때문으로, 실제 애플리케이션
레벨에서 조치할 수 없는 취약점입니다.

### CVE-2026-24049 | wheel 파일 권한 변경 취약점

wheel 패키지의 unpack 함수에서 악의적으로 조작된 wheel 파일을 통해
시스템 파일 권한을 변경할 수 있는 취약점입니다.

AI 보고서 권고에 따라 requirements.txt에 wheel 버전을 고정했습니다.

<img width="600" height="291" alt="image" src="https://github.com/user-attachments/assets/9e1326cc-4e2c-44d5-89e7-7eed13d24556" />

Before: wheel 미명시 (0.45.1 자동 설치)

<img width="500" height="319" alt="image" src="https://github.com/user-attachments/assets/485223b8-8683-41bb-a7bb-243ce96eb9de" />

After wheel==0.46.3

<img width="700" height="194" alt="image" src="https://github.com/user-attachments/assets/ced7339e-2666-424b-9394-59c87fb29149" />

wheel 0.45.1 -> 0.46.3 업그레이드 적용 확인.

0.46.3으로 업그레이드 후에도 Trivy 재스캔에서 계속 탐지됩니다.
CVE의 공식 패치 버전이 아직 확정되지 않아 Trivy 데이터베이스에
수정 버전 정보가 없는 상태입니다.

### 전체 결과 요약

| CVE | 패키지 | 수정 시도 | 결과 | 수정 불가 이유 |
|------|------|------|------|------|
| CVE-2026-0861 | glibc | Dockerfile apt-get upgrade 추가 | ❌ 미해결 | Debian 저장소 패치 버전 미배포 |
| CVE-2026-23949 | jaraco.context | - | ❌ 해당없음 | 컨테이너 미설치, google-genai 간접 의존성 |
| CVE-2026-24049 | wheel | 0.45.1 → 0.46.3 업그레이드 | ⚠️ 부분 적용 | CVE 공식 패치 버전 미확정 |

### 개선 방향

단기: CVE-2026-24049 공식 패치 버전 확정 시 requirements.txt 버전 수정만으로
즉시 적용 가능합니다. 파이프라인이 이미 구성되어 있어 자동 배포됩니다.

중기: Docker 베이스 이미지를 주기적으로 최신 버전으로 교체하는 자동화를 구성하여
glibc 계열 취약점을 선제 대응합니다.

장기: Dependabot 또는 Renovate Bot 도입으로 의존성 패키지 버전을 자동으로
최신 상태로 유지합니다.

---
[← 이전: Performance Test](https://github.com/kang-4257/kang-inho-practice/wiki/Performance-Test) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home)