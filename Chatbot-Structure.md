```mermaid
graph TD
    %% 사용자 입력
    User[👤 사용자] --> Chat[💬 채팅 UI]
    Chat --> Input[📝 사용자 질문]
    
    %% LangGraph 워크플로우 시작
    Input --> LG_START[🚀 LangGraph<br/>워크플로우 시작]
    
    %% 의도 분석 노드
    LG_START --> INTENT[🧠 의도 분석<br/>LLM 기반]
    INTENT --> INTENT_CHECK{질문 유형 분류}
    
    %% 분기별 처리
    INTENT_CHECK -->|경제 용어 질문| TERM_NODE[📚 용어 설명 노드]
    INTENT_CHECK -->|일정 관련 질문| SCHEDULE_NODE[📅 일정 조회 노드]
    INTENT_CHECK -->|투자 조언 요청| ADVICE_NODE[💡 투자 가이드 노드]
    INTENT_CHECK -->|일반 대화| GENERAL_NODE[🗣️ 일반 대화 노드]
    
    %% 각 노드별 처리
    TERM_NODE --> TERM_CHAIN[🔗 용어 설명 Chain<br/>RAG + 초보자 맞춤]
    SCHEDULE_NODE --> SCHEDULE_CHAIN[🔗 일정 조회 Chain<br/>DB 검색 + 해석]
    ADVICE_NODE --> ADVICE_CHAIN[🔗 투자 가이드 Chain<br/>안전한 조언 생성]
    GENERAL_NODE --> GENERAL_CHAIN[🔗 일반 대화 Chain<br/>친근한 응답]
    
    %% 데이터 소스 연결
    TERM_CHAIN --> VECTOR_DB[(🔍 벡터 DB<br/>용어 사전)]
    SCHEDULE_CHAIN --> EVENT_DB[(📅 경제일정 DB)]
    ADVICE_CHAIN --> GUIDELINE_DB[(📋 투자 가이드라인 DB)]
    
    %% LLM 호출
    TERM_CHAIN --> LLM[🧠 LLM API<br/>OpenAI/Claude/Gemini]
    SCHEDULE_CHAIN --> LLM
    ADVICE_CHAIN --> LLM
    GENERAL_CHAIN --> LLM
    
    %% 사용자 컨텍스트 활용
    TERM_CHAIN --> USER_CONTEXT[(👤 사용자 컨텍스트<br/>레벨/성향/히스토리)]
    SCHEDULE_CHAIN --> USER_CONTEXT
    ADVICE_CHAIN --> USER_CONTEXT
    
    %% 응답 후처리
    TERM_CHAIN --> POST_PROCESS[⚙️ 응답 후처리<br/>안전성 검증]
    SCHEDULE_CHAIN --> POST_PROCESS
    ADVICE_CHAIN --> POST_PROCESS
    GENERAL_CHAIN --> POST_PROCESS
    
    %% 에러 처리
    POST_PROCESS --> ERROR_CHECK{⚠️ 에러 체크}
    ERROR_CHECK -->|에러 발생| FALLBACK[🔄 Fallback 응답]
    ERROR_CHECK -->|정상| RESPONSE_GEN[📤 최종 응답 생성]
    FALLBACK --> OUTPUT[💬 사용자에게 응답]
    
    %% 최종 응답 생성
    RESPONSE_GEN --> MEMORY[🧠 대화 메모리 저장]
    RESPONSE_GEN --> OUTPUT
    
    %% 대화 완료 후 처리
    OUTPUT --> CONVERSATION_END{🏁 대화 종료?}
    CONVERSATION_END -->|대화 계속| Input
    CONVERSATION_END -->|대화 종료| EXP_REWARD[🎯 경험치 지급<br/>+3 EXP]
    EXP_REWARD --> LEVEL_UPDATE[📈 레벨 업데이트]
    LEVEL_UPDATE --> USER_CONTEXT
    
    %% 선택적 피드백
    OUTPUT --> FEEDBACK{👍👎 사용자 피드백<br/>선택사항}
    FEEDBACK --> ANALYTICS[📊 대화 품질 분석]
    
    %% LangGraph 상태 관리
    LG_START --> STATE[📊 LangGraph State<br/>대화 상태 관리]
    STATE --> INTENT
    STATE --> TERM_NODE
    STATE --> SCHEDULE_NODE
    STATE --> ADVICE_NODE
    STATE --> GENERAL_NODE
    
    %% Tools 연결
    SCHEDULE_CHAIN --> TOOLS[🛠️ LangChain Tools<br/>DB 조회/API 호출]
    TOOLS --> EVENT_DB
    TOOLS --> EXTERNAL_API[🌐 외부 API<br/>실시간 데이터]
    
    %% 스타일링
    classDef input fill:#3b82f6,stroke:#1e40af,stroke-width:2px,color:#fff
    classDef workflow fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff
    classDef chain fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    classDef data fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    classDef llm fill:#ef4444,stroke:#dc2626,stroke-width:2px,color:#fff
    classDef output fill:#ec4899,stroke:#be185d,stroke-width:2px,color:#fff
    
    class User,Chat,Input input
    class LG_START,INTENT,INTENT_CHECK,STATE,POST_PROCESS,ERROR_CHECK,CONVERSATION_END workflow
    class TERM_NODE,SCHEDULE_NODE,ADVICE_NODE,GENERAL_NODE,TERM_CHAIN,SCHEDULE_CHAIN,ADVICE_CHAIN,GENERAL_CHAIN,TOOLS chain
    class VECTOR_DB,EVENT_DB,GUIDELINE_DB,USER_CONTEXT,MEMORY data
    class LLM,EXTERNAL_API llm
    class RESPONSE_GEN,OUTPUT,FEEDBACK,FALLBACK,EXP_REWARD,LEVEL_UPDATE,ANALYTICS output
```