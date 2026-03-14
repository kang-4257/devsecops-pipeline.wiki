
## DB 스키마 설명

본 애플리케이션은 SQLAlchemy ORM을 통해 테이블을 자동 생성합니다.
총 6개의 테이블로 구성되어 있으며 사용자, 게시글, 댓글, 보안 스캔 데이터를 관리합니다.

## 테이블 관계 설명

- users 1 : N posts (사용자 한 명이 여러 게시글 작성 가능)
- posts 1 : N comments (게시글 하나에 여러 댓글 가능)
- trivy_scans 1 : N vulnerability_logs (스캔 하나에 여러 CVE 취약점 기록)

## 테이블 정의

### users
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | Integer | PK |
| username | String | 사용자 아이디 (유니크) |
| hashed_password | String | bcrypt 해시 비밀번호 |
| role | String | 권한 (user / admin) |

### posts
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | Integer | PK |
| title | String | 게시글 제목 |
| content | String | 게시글 내용 |
| summary | String | AI 요약 (nullable) |
| status | String | 게시글 상태 (nullable) |
| owner_id | Integer | FK → users.id |
| created_at | DateTime | 작성일시 |

### comments
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | Integer | PK |
| content | String | 댓글 내용 |
| post_id | Integer | FK → posts.id |
| owner_id | Integer | FK → users.id |

### trivy_scans
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | Integer | PK |
| scanned_at | DateTime | 스캔 일시 |
| image_tag | String | 스캔한 이미지 태그 |
| critical | Integer | Critical 취약점 수 |
| high | Integer | High 취약점 수 |
| medium | Integer | Medium 취약점 수 |
| low | Integer | Low 취약점 수 |
| ai_guide | String | AI 분석 리포트 |

### vulnerability_logs
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | Integer | PK |
| scan_id | Integer | FK → trivy_scans.id |
| cve_id | String | CVE ID |
| severity | String | 심각도 (CRITICAL/HIGH/MEDIUM/LOW) |
| description | String | 취약점 설명 |
| ai_analysis_report | String | AI 분석 결과 |
| created_at | DateTime | 기록 일시 |

## 다이어그램
```mermaid
erDiagram
    users {
        int id PK
        string username
        string hashed_password
        string role
    }
    posts {
        int id PK
        string title
        string content
        string summary
        string status
        int owner_id FK
        datetime created_at
    }
    comments {
        int id PK
        string content
        int post_id FK
        int owner_id FK
    }
    trivy_scans {
        int id PK
        datetime scanned_at
        string image_tag
        int critical
        int high
        int medium
        int low
        string ai_guide
    }
    vulnerability_logs {
        int id PK
        int scan_id FK
        string cve_id
        string severity
        string description
        string ai_analysis_report
        datetime created_at
    }
    
    users ||--o{ posts : "작성"
    posts ||--o{ comments : "포함"
    trivy_scans ||--o{ vulnerability_logs : "포함"
```

---
[← 이전: Application Architecture](https://github.com/kang-4257/kang-inho-practice/wiki/Application-Architecture) | [목록](https://github.com/kang-4257/kang-inho-practice/wiki/Home) | [다음: Infra Architecture →](https://github.com/kang-4257/kang-inho-practice/wiki/Infra-Architecture)