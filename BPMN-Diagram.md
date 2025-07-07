```mermaid
graph TD
    %% 진입 경로 분기
    A[서비스 접속] --> B{진입 경로}
    B -->|직접 접속| C[메인 페이지]
    B -->|구글 캘린더 링크| D[URL 파라미터 파싱]
    
    %% 직접 접속 플로우
    C --> E{로그인 흔적 없음 + 구글 계정 로그인?}
    E -->|No| F[구글 로그인 화면 + 이미 로그인 돼 있으면 스킵]
    E -->|Yes| G{기존 사용자?  - 기존 사용자인데 로그인 하지 않은 경우, 더미 데이터 기반 화면 보여줌}
    
    F --> H{신규 사용자? = 로그인 흔적 없음 + 구글 계정 로그인 안 됨}
    H --> I[신규 사용자]
    
    %% 신규 사용자 온보딩
    H -->|Yes| J[환영 메시지 + 튜토리얼 + 우리 서비스가 무슨 서비스인지]
    H -->|No| K[기존 사용자 데이터 로드]
    
    J --> L[챗봇 UI 활성화]
    L --> M[챗봇: 투자 경험 수준 설문]
    M --> N[챗봇: 투자 성향 설문]
    N --> O[챗봇: 관심 분야 설문]
    O --> P[사용자 프로필 생성]
    P --> Q[메모리에 사용자 정보 저장]
    Q --> R[챗봇 UI 종료]
    
    %% 구글 캘린더 링크 진입 플로우
    D --> S[컨텐츠 ID 추출]
    S --> T{사용자 인증?}
    T -->|No| U[구글 로그인 요청]
    T -->|Yes| V[해당 일정 직접 이동]
    
    U --> W[구글 OAuth 인증]
    W --> X{기존 사용자?}
    X -->|No| Y[챗봇 UI 활성화]
    X -->|Yes| Z[사용자 데이터 로드]
    
    Y --> AA[챗봇: 환영 메시지]
    AA --> BB[챗봇: 투자 경험 수준 설문]
    BB --> CC[챗봇: 투자 성향 설문]
    CC --> DD[챗봇: 관심 분야 설문]
    DD --> EE[사용자 프로필 생성]
    EE --> FF[메모리에 사용자 정보 저장]
    FF --> GG[챗봇 UI 종료]
    GG --> V
    Z --> V
    
    %% 통합 캘린더 화면
    G -->|Yes| BB[통합 캘린더 화면 로드]
    K --> BB
    R --> BB
    V --> CC[특정 일정 상세 화면]
    
    BB --> DD[사용자 레벨 확인]
    DD --> EE[개인 캘린더 데이터 로드]
    DD --> FF[서비스 메인 캘린더 데이터 로드]
    
    EE --> GG[구글 캘린더 API 호출]
    FF --> HH[레벨별 큐레이션 데이터 로드]
    
    GG --> KK[통합 캘린더 렌더링]
    HH --> JJ[서비스 일정 필터링]
    
    JJ --> KK
    
    KK --> LL[오늘의 주요 일정 하이라이트]
    LL --> MM{사용자 액션}
    
    %% 사용자 액션 분기
    MM -->|일정 클릭| NN[일정 상세 조회]
    MM -->|질문 버튼| OO[챗봇 UI 활성화]
    MM -->|캘린더 네비게이션| PP[다른 날짜 조회]
    
    %% 일정 상세 처리
    NN --> SS[일정 해석 표시]
    CC --> SS
    
    SS --> TT{구글 캘린더 연동?}
    TT -->|Yes| UU[구글 캘린더 일정 생성]
    TT -->|No| VV[내부 즐겨찾기만 저장]
    
    UU --> WW[일정 description에 서비스 링크 추가]
    WW --> XX[구글 캘린더 동기화]
    
    %% 챗봇 세션 관리
    OO --> YY[이전 대화 기록 로드]
    YY --> ZZ[챗봇: 질문 접수]
    ZZ --> AAA[사용자 프로필 기반 답변 생성]
    AAA --> BBB[챗봇: 맞춤형 해석 제공]
    BBB --> CCC{추가 질문?}
    
    CCC -->|Yes| DDD[챗봇: 후속 질문 답변]
    CCC -->|No| EEE[대화 기록 저장]
    
    DDD --> CCC
    EEE --> FFF[챗봇 UI 최소화]
    
    %% 외부 데이터 수집 및 큐레이션 시스템
    GGG[데이터 수집 스케줄러] --> HHH[금융 일정 수집]
    
    HHH --> III[일정 데이터 정규화]
    III --> JJJ[큐레이션 엔진]
    
    %% 큐레이션 엔진 세부 처리
    JJJ --> KKK[일정 중요도 분석]
    KKK --> LLL[레벨별 일정 필터링]
    
    LLL --> MMM[큐레이션 데이터 저장]
    MMM --> NNN[캐시 업데이트]
    NNN --> OOO[서비스 데이터 반영]
    
    %% 큐레이션 데이터 활용
    OOO --> HH
    
    %% 사용자 레벨 관리
    FFF --> GGGG[사용자 활동 기록]
    SS --> GGGG
    VV --> GGGG
    
    GGGG --> HHHH{레벨업 조건 충족?}
    HHHH -->|Yes| IIII[레벨업 알림]
    HHHH -->|No| JJJJ[경험치 적립]
    
    IIII --> KKKK[새로운 기능 해제]
    JJJJ --> BB
    KKKK --> LLLL[큐레이션 레벨 업데이트]
    LLLL --> BB
    
    %% 외부 API 연동
    MMMM[Google Calendar API] --> GG
    MMMM --> UU
    NNNN[Google OAuth API] --> H
    NNNN --> W
    OOOO[Google Login API] --> F
    
    %% 외부 데이터 소스
    PPPP[경제 지표 API] --> HHH
    QQQQ[증권사 API] --> HHH
    RRRR[정부 발표 API] --> HHH
    
    classDef userFlow fill:#e1f5fe
    classDef chatbotFlow fill:#f3e5f5
    classDef googleIntegration fill:#e8f5e8
    classDef curationEngine fill:#fff3e0
    classDef dataCollection fill:#f1f8e9
    classDef externalAPI fill:#ffebee
    
    class A,B,C,E,G,BB,DD,EE,FF,KK,LL,MM,NN,PP,QQ,RR,SS,TT,VV,BBBB,CCCC,GGGG,HHHH,IIII,JJJJ,KKKK userFlow
    class J,L,M,N,O,OO,YY,ZZ,AAA,BBB,CCC,DDD,EEE,FFF,FFFF chatbotFlow
    class F,H,I,U,W,X,UU,WW,XX,MMMM,NNNN,OOOO googleIntegration
    class GGG,HHH,OOO,PPP,QQQ,RRR,SSS,TTT,UUU,VVV,WWW,XXX,YYY,ZZZ,AAAA,LLLL curationEngine
    class III,JJJ,KKK,LLL,MMM,NNN dataCollection
    class PPPP,QQQQ,RRRR,SSSS externalAPI
```