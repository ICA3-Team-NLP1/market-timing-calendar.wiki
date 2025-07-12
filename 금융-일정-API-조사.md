# 📘 증시 일정 수집 백관라운드 문서

## 1. 시중의 증시일정 API들 및 증시 관련 API 비교

| API 서비스                                  | 제공 기구/서비스            | 주요 제공 데이터           | 한국어 지원 | 가격                 | 비고                  |
| ---------------------------------------- | -------------------- | ------------------- | ------ | ------------------ | ------------------- |
| **FRED (Federal Reserve Economic Data)** | 미국 세인트루이스 연방은행       | 경제 지표, 발표 일정, 금리 등  | ❌      | 무료                 | 미국 경제 일정에 강점        |
| **Investing.com API (비공식)**              | Investing.com        | 전세계 경제 캘린더, 지표, 이벤트 | ❌      | 유료 (또는 비공식 API 사용) | 실시간성 우수, HTML 파싱 필요 |
| **Econoday**                             | Econoday Inc.        | 글로벌 경제 일정 및 해석      | ❌      | 유료                 | 분석 포함된 일정 제공        |
| **Trading Economics API**                | tradingeconomics.com | 경제 지표, 일정, 시장 뉴스    | ❌      | 부분 무료              | RESTful API 제공      |
| **BOK ECOS**                             | 한국은행                 | 한국 경제 지표 및 발표 일정    | ⭕      | 무료                 | 한국 중심               |
| **KSD 공시 API**                           | 한국예탁결제원              | 기업 공시, 배당일 등        | ⭕      | 무료                 | 증시 일정 보완용           |
| **OpenFIGI / Bloomberg**                 | Bloomberg            | 종목 기준 정보, 식별자 검색    | ❌      | 조건부 무료             | 일정 자체는 X            |

---

## 2. API 결정 판단 기준 및 원천 요구사항

평가 보급: [GitHub Wiki](https://github.com/ICA3-Team-NLP1/market-timing-calendar/wiki)

### 특정 요구사항

* 투자자 관점의 일정 통합 제공 (금리, GDP 발표, 실적 발표 등)
* 발표 시각의 실시간성 또는 선공지 정보
* “이벤트 해석 및 중요도 추출”을 위한 structured API
* 크롤링 지양, 공식 API 우선
* 글로벌/한국 일정 모두 포함 (MVP에서는 미국 중심 우선)
* 학습용 데이터셋 확보를 위한 대량 호출 가능 여부

판단: **FRED API** 를 메인 데이터 소스로 선정

---

## 3. FRED API 주요 기능 및 프로젝트 내 활용

`/background/` 디렉토리 내 코드 기준:

| 사용 기능                 | 설명               | 관련 코드 함수                         |
| --------------------- | ---------------- | -------------------------------- |
| `fred/releases/dates` | 경제지표 발표 일정 조회    | `fetch_fred_release_dates`       |
| `fred/release`        | 개별 경제지표 발표 정보 조회 | `get_release_id_from_name`       |
| `fred/release/series` | 특정 발표의 시계열 목록 조회 | `get_representative_series_info` |

> ❗ `fred/releases` API는 전체 경제지표 목록을 가져오는 API이나 본 프로젝트에서는 직접 사용하지 않음. 대신 개별 release\_id에 기반하여 접근함.

---

## 4. FRED API 상세 문서 (input/output/예시)

### 🔹 발표 일정 조회

* **Endpoint**: `https://api.stlouisfed.org/fred/releases/dates`
* **Parameters**:

  * `release_id`: 발표 ID (required)
  * `file_type=json`
  * `api_key`: FRED API Key
* **cURL 예시**:

  ```bash
  curl "https://api.stlouisfed.org/fred/releases/dates?release_id=53&file_type=json&api_key=YOUR_KEY"
  ```
* **Response 예시**:

  ```json
  {
    "realtime_start": "2023-01-01",
    "realtime_end": "2025-01-01",
    "release_dates": [
      {"date": "2024-06-28"},
      {"date": "2024-05-31"}
    ]
  }
  ```

---

### 🔹 개별 발표 정보 조회

* **Endpoint**: `https://api.stlouisfed.org/fred/release`
* **Parameters**:

  * `release_id`
  * `file_type=json`
  * `api_key`
* **cURL 예시**:

  ```bash
  curl "https://api.stlouisfed.org/fred/release?release_id=53&file_type=json&api_key=YOUR_KEY"
  ```
* **Response 예시**:

  ```json
  {
    "releases": [
      {
        "id": 53,
        "name": "Gross Domestic Product",
        "press_release": true,
        "link": "https://fred.stlouisfed.org/release?rid=53"
      }
    ]
  }
  ```

---

### 🔹 특정 발표의 시계열 목록 조회

* **Endpoint**: `https://api.stlouisfed.org/fred/release/series`
* **Parameters**:

  * `release_id`
  * `file_type=json`
  * `api_key`
* **cURL 예시**:

  ```bash
  curl "https://api.stlouisfed.org/fred/release/series?release_id=53&file_type=json&api_key=YOUR_KEY"
  ```

---

📆 참고: [FRED 공식 API 문서](https://fred.stlouisfed.org/docs/api/fred/)
