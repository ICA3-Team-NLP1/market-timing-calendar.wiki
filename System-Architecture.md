## 시스템 아키텍처 개요

이 섹션에서는 프로젝트의 전반적인 시스템 아키텍처를 설명합니다.

### 아키텍처 다이어그램

```mermaid
graph TD
    Client["🖥️ 클라이언트 (웹/앱)"] --> |REST 요청| API["🌐 API 게이트웨이"]

    API --> Auth["🔒 인증/권한 서비스 (JWT, OAuth)"]
    API --> Core["⚙️ 핵심 서비스 (캘린더/챗봇/레벨링)"]
    Core --> UserDB["🗄️ 사용자 DB (PostgreSQL)"]
    Core --> CalendarDB["🗄️ 일정 DB (PostgreSQL)"]
    Core --> Cache["⚡ 캐시 (Redis)"]
    Core --> Storage["📂 스토리지 (S3)"]
    Core --> Queue["📨 메시지 큐 (Celery + Redis)"]
    Core --> Payment["💳 결제 시스템 (Stripe/Toss)"]
    Core --> Community["🗨️ 커뮤니티 API"]

    Queue --> Worker["👷 백그라운드 워커 (레벨 관리/데이터 수집)"]
    Worker --> UserDB
    Worker --> CalendarDB
    Worker --> Storage

    Core --> VectorDB["🔍 벡터 DB (FAISS/Weaviate)"]
    Core --> LLM["🤖 LLM API (GPT-4o)"]
    VectorDB --> LLM

```

### 구성 요소

- **클라이언트 (웹/모바일)**: 사용자가 시스템과 상호작용하는 인터페이스입니다. React.js로 구현된 웹 클라이언트와 모바일 앱을 포함합니다.
- **API 게이트웨이 (FastAPI/Django)**: 모든 클라이언트 요청을 받아 적절한 서비스로 라우팅하며, 인증과 권한 검사를 수행합니다.
- **인증 서비스 (JWT, OAuth)**: 사용자 인증 및 권한 관리를 담당하며, JWT와 OAuth 프로토콜을 사용하여 보안을 강화합니다.
- **핵심 서비스**: 캘린더 및 챗봇 로직을 포함한 애플리케이션의 주요 비즈니스 로직을 처리합니다.
- **데이터베이스 (PostgreSQL)**: 영구적인 데이터 저장소로 사용자 정보, 캘린더 이벤트 등의 데이터를 관계형 데이터베이스에 저장합니다.
- **캐시 (Redis)**: 자주 액세스하는 데이터를 임시 저장하여 시스템 성능을 향상시킵니다.
- **스토리지 (S3)**: 사용자 업로드 파일, 이미지 등 바이너리 데이터를 저장합니다.
- **메시지 큐 (Celery + Redis)**: 비동기 작업을 위한 메시지 전달 시스템으로, 시스템 부하를 분산시킵니다.
- **백그라운드 워커**: 데이터 수집, 전처리 등 시간이 오래 걸리는 작업을 비동기적으로 처리합니다.
- **벡터 DB (FAISS/Weaviate)**: 텍스트 임베딩을 저장하고 유사성 검색을 지원하는 특수 데이터베이스입니다.
- **LLM API (GPT-4o)**: 자연어 처리와 생성을 위한 대규모 언어 모델 API로, 챗봇 기능을 강화합니다.### 기술 스택| **구성 요소** | **기술** | **설명** |
| --- | --- | --- |
| 프론트엔드 | React.js | 웹 및 모바일 클라이언트 구현 |
| 백엔드 | FastAPI/Django | API 게이트웨이 및 핵심 서비스 구현 |
| 인증 | JWT, OAuth | 사용자 인증 및 권한 관리 |
| 데이터베이스 | PostgreSQL | 영구 데이터 저장 |
| 캐시 | Redis | 데이터 캐싱 및 메시지 큐 지원 |
| 메시지 큐 | Celery + Redis | 비동기 작업 처리 |
| 스토리지 | AWS S3 | 바이너리 데이터 저장 |
| 벡터 데이터베이스 | FAISS/Weaviate | 텍스트 임베딩 저장 및 유사성 검색 |
| AI 모델 | GPT-4o | 자연어 처리 및 생성 |
| 인프라 | Docker, Kubernetes | 컨테이너화 및 오케스트레이션 |
| CI/CD | GitHub Actions | 지속적 통합 및 배포 |
| 모니터링 | Prometheus, Grafana | 시스템 성능 및 오류 모니터링 |
### 데이터 흐름

```mermaid
sequenceDiagram
    participant C as 🖥️ 클라이언트 (웹/앱)
    participant A as 🌐 API 게이트웨이
    participant Auth as 🔒 인증/권한 서비스
    participant S as ⚙️ 핵심 서비스 (레벨링/구독)
    participant DB as 🗄️ 사용자 및 일정 DB
    participant P as 💳 결제 시스템
    participant V as 🔍 벡터 DB (RAG 검색)
    participant LLM as 🤖 LLM API (GPT-4o)

    %% 일정 요청 처리
    C->>A: 일정 요청 (GET /calendar)
    A->>Auth: 사용자 인증 및 레벨 확인
    Auth->>A: 사용자 레벨 및 구독 상태 반환
    A->>S: 일정 요청 전달 + 사용자 레벨
    S->>DB: 일정 데이터 조회 (레벨별 필터링)
    DB->>S: 일정 데이터 반환
    S->>DB: 일정 조회 기록 및 가산점 +2점
    S->>A: 일정 데이터 응답
    A->>C: 캘린더 일정 표시

    %% 챗봇 질문 처리
    C->>A: 챗봇 질문 (POST /chat)
    A->>Auth: 사용자 인증 및 레벨 확인
    Auth->>A: 사용자 레벨 및 구독 상태 반환
    A->>S: 질문 전달 + 사용자 레벨
    S->>V: 관련 문서 검색 (RAG)
    V->>S: 유사 문서 반환
    S->>LLM: 문서 컨텍스트 포함 질문
    LLM->>S: 자연어 답변 생성 (레벨별 난이도 조절)
    S->>DB: 챗봇 사용 기록 및 가산점 +3점
    S->>A: 챗봇 답변 응답
    A->>C: 챗봇 답변 표시

    %% 결제 처리
    C->>A: 구독 결제 요청
    A->>P: 결제 API 호출 (Stripe/Toss)
    P->>A: 결제 성공
    A->>S: 사용자 구독 상태 업데이트 (레벨에 따른 할인 적용)
    S->>DB: 구독 상태 저장
    S->>A: 결제 결과 응답
    A->>C: 결제 성공 알림 및 기능 해제
```

### 확장성 고려사항

이 아키텍처는 수평적 확장이 가능하도록 설계되었습니다. 각 구성 요소는 독립적으로 확장할 수 있으며, 마이크로서비스 아키텍처를 통해 개별 서비스를 독립적으로 배포하고 확장할 수 있습니다.

### 보안 고려사항

- 모든 통신은 TLS/SSL을 통해 암호화
- 토큰 기반 인증 시스템 구현
- 민감한 데이터는 암호화하여 저장
- 정기적인 보안 감사 및 취약점 검사 수행