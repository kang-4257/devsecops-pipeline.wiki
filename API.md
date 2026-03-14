
## 인증 방식

세션 기반 인증을 사용합니다. 로그인 성공 시 서버 측 세션에 사용자 정보가 저장되며,
이후 요청에서 세션 쿠키를 통해 인증 상태를 유지합니다.

내부 API(/api/trivy-report)는 X-API-Key 헤더를 통한 API 키 인증을 사용합니다.

## 에러 코드

| 상태 코드 | 설명 |
|------|------|
| 303 | 리다이렉트 (로그인 성공/실패, 게시글 처리 후 이동) |
| 401 | 인증 실패 (API 키 불일치) |
| 403 | 권한 없음 (관리자 전용 페이지 접근, 타인 게시글/댓글 수정/삭제 시도) |
| 404 | 리소스 없음 (존재하지 않는 게시글 조회) |

## 엔드포인트 목록

### 인증

| 메서드 | 경로 | 설명 | 인증 필요 |
|------|------|------|------|
| GET | / | 로그인 페이지 | X |
| POST | /login | 로그인 처리 | X |
| GET | /register | 회원가입 페이지 | X |
| POST | /register | 회원가입 처리 | X |
| GET | /logout | 로그아웃 | O |

### 게시판

| 메서드 | 경로 | 설명 | 인증 필요 |
|------|------|------|------|
| GET | /main | 게시글 목록 | O |
| GET | /write | 게시글 작성 페이지 | O |
| POST | /write | 게시글 작성 처리 | O |
| GET | /post/{post_id} | 게시글 상세 조회 | O |
| GET | /post/{post_id}/edit | 게시글 수정 페이지 | O |
| POST | /post/{post_id}/edit | 게시글 수정 처리 | O |
| POST | /post/{post_id}/delete | 게시글 삭제 | O |
| GET | /my-posts | 내 게시글 목록 | O |

### 댓글
| 메서드 | 경로 | 설명 | 인증 필요 |
|------|------|------|------|
| POST | /post/{post_id}/comment | 댓글 작성 | O |
| GET | /comment/{comment_id}/edit | 댓글 수정 페이지 | O |
| POST | /comment/{comment_id}/edit | 댓글 수정 처리 | O |
| POST | /comment/{comment_id}/delete | 댓글 삭제 | O |

### 관리자

| 메서드 | 경로 | 설명 | 인증 필요 |
|------|------|------|------|
| GET | /admin | 관리자 대시보드 | 관리자 |
| GET | /admin/users | 사용자 목록 | 관리자 |
| POST | /admin/users/{user_id}/delete | 사용자 삭제 | 관리자 |
| GET | /admin/posts | 전체 게시글 목록 | 관리자 |
| GET | /admin/trivy | Trivy 스캔 이력 | 관리자 |
| GET | /admin/trivy/{scan_id}/vulns | 취약점 상세 조회 | 관리자 |

### 내부 API

| 메서드 | 경로 | 설명 | 인증 방식 |
|------|------|------|------|
| POST | /api/trivy-report | Trivy 스캔 결과 수신 및 DB 저장 | X-API-Key |

---
[← 이전: Home](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Application Architecture →](https://github.com/kang-4257/kang-inho-practice/wiki/Application-Architecture)

