1. 현황
- [기획안](서비스-기획서-(BRD))
- 전체 시스템플로우 차트
```mermaid
graph TD
    %% 사용자
    User[👤 사용자] --> App[📱 웹 앱<br/>React.js]
    
    %% 인증
    App --> Auth{🔐 인증<br/>Supabase/Firebase/Cognito}
    
    %% 메인 기능들
    App --> Calendar[📅 캘린더]
    App --> Chatbot[🤖 AI 챗봇]
    App --> Profile[👤 사용자 프로필]
    
    %% 백엔드 API
    Calendar --> API[⚙️ API<br/>FastAPI Routes]
    Chatbot --> LangChain[🔗 LangChain & LangGraph<br/>AI 워크플로우 엔진]
    Profile --> API
    
    %% 데이터베이스
    Auth --> DB[(🗄️ 데이터베이스<br/>사용자/일정/콘텐츠)]
    API --> DB
    
    %% 외부 서비스
    API --> DataSources[📊 데이터 소스<br/>한국은행/연준/Yahoo Finance]
    LangChain --> LLM[🧠 LLM API<br/>OpenAI/Claude/Gemini]
    API --> Notifications[📢 알림<br/>푸시/이메일]
    
    %% 배포
    App --> Vercel[🚀 Vercel<br/>배포 & 호스팅]
    
    %% 스타일링
    classDef frontend fill:#3b82f6,stroke:#1e40af,stroke-width:2px,color:#fff
    classDef backend fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    classDef data fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    classDef external fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    
    class User,App,Calendar,Chatbot,Profile frontend
    class Auth,API,LangChain backend
    class DB data
    class DataSources,LLM,Notifications,Vercel external
```
- 개발일정 (초안) [링크](Minimum-Visible-Product)
- Langgraph 구조 (초안) [링크](Chatbot-Structure)

2. 질문사항
- MVP & 개발일정에 대한 리뷰 부탁 드립니다.
- 전체 시스템 구조에 대한 리뷰 부탁 드립니다.

3. 멘토링 의견