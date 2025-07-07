1. 현황
- [기획안](서비스-기획서-(BRD))
- 전체 시스템 구조 [링크](System-Architecture)
```mermaid
graph TD
    %% 클라이언트
    Client[🖥️ 클라이언트<br/>웹/모바일 앱<br/>React.js] --> API[🌐 API 게이트웨이<br/>FastAPI]
    
    %% 인증 및 권한
    API --> Auth[🔒 인증/권한 서비스<br/>JWT + OAuth]
    
    %% 핵심 서비스들
    API --> Core[⚙️ 핵심 서비스<br/>캘린더/챗봇/레벨링]
    API --> Community[🗨️ 커뮤니티 API<br/>사용자 소통]
    API --> Payment[💳 결제 시스템<br/>Stripe/Toss]
    
    %% 데이터베이스들
    Core --> UserDB[🗄️ 사용자 DB<br/>PostgreSQL]
    Core --> CalendarDB[🗄️ 일정 DB<br/>PostgreSQL]
    Community --> UserDB
    Payment --> UserDB
    
    %% AI 및 벡터 검색
    Core --> VectorDB[🔍 벡터 DB<br/>FAISS/Weaviate<br/>RAG 검색]
    Core --> LLM[🤖 LLM API<br/>GPT-4o]
    VectorDB --> LLM
    
    %% 캐시 및 스토리지
    Core --> Cache[⚡ 캐시<br/>Redis]
    Core --> Storage[📂 스토리지<br/>AWS S3]
    
    %% 비동기 처리
    Core --> Queue[📨 메시지 큐<br/>Celery + Redis]
    Queue --> Worker[👷 백그라운드 워커<br/>데이터 수집/레벨 관리]
    
    %% 워커와 데이터베이스 연결
    Worker --> UserDB
    Worker --> CalendarDB
    Worker --> Storage
    Worker --> DataSources[📊 외부 데이터 소스<br/>한국은행/연준/Yahoo Finance]
    
    %% 인프라 및 운영
    API --> Docker[🐳 Docker<br/>컨테이너화]
    Docker --> K8s[☸️ Kubernetes<br/>오케스트레이션]
    K8s --> Monitoring[📊 모니터링<br/>Prometheus + Grafana]
    
    %% CI/CD
    Client --> CICD[🚀 CI/CD<br/>GitHub Actions]
    CICD --> K8s
    
    %% 보안
    Auth --> Security[🛡️ 보안<br/>TLS/SSL + 암호화]
    Security --> API
    
    %% 스타일링
    classDef frontend fill:#3b82f6,stroke:#1e40af,stroke-width:2px,color:#fff
    classDef gateway fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    classDef service fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    classDef database fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    classDef ai fill:#ef4444,stroke:#dc2626,stroke-width:2px,color:#fff
    classDef infra fill:#6b7280,stroke:#4b5563,stroke-width:2px,color:#fff
    classDef external fill:#ec4899,stroke:#be185d,stroke-width:2px,color:#fff
    
    class Client frontend
    class API,Auth,Security gateway
    class Core,Community,Payment,Worker service
    class UserDB,CalendarDB,Cache,Storage,Queue database
    class VectorDB,LLM ai
    class Docker,K8s,Monitoring,CICD infra
    class DataSources external

```

- 개발일정 (초안) [링크](Minimum-Visible-Product)
- Langgraph 구조 (초안) [링크](Chatbot-Structure)
- 프롬프트 인핸서에 대한 검토 내용 [링크](https://github.com/ICA3-Team-NLP1/market-timing-calendar/wiki/%EB%AC%B4%EB%A3%8C-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8-%EC%9D%B8%ED%95%B8%EC%84%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B9%84%EA%B5%90%ED%91%9C)
2. 질문사항
- 전체 시스템 구조에 대한 리뷰 부탁 드립니다.
- MVP & 개발일정에 대한 리뷰 부탁 드립니다.

3. 멘토링 의견