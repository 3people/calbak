# 프로젝트 기술 명세서: 국내 증시 캘린더 (MVP)

## 1. 개요 (Project Overview)

- **프로젝트명:** Stock Calendar MVP (가칭)
- **목표:** 국내 주식 시장(KOSPI, KOSDAQ) 투자자를 위한 핵심 일정(실적 발표, 보호예수 해제) 제공 및 알림 서비스.
- **핵심 기능:**
  1. **캘린더 뷰:** 월별/일별 주요 증시 이벤트 시각화.
  2. **실적 발표 알림:** 잠정 실적 공시(Open DART) 포착 즉시 푸시 알림.
  3. **보호예수(Lock-up) 해제:** 의무보유 해제 일정 및 물량 비중 데이터 제공.

---

## 2. 시스템 아키텍처 (System Architecture)

### 2.1 데이터 파이프라인 (Data Pipeline)

1. **Collector (수집기):** Python 또는 Node.js 스크립트. Open DART API와 SEIBro(또는 공공데이터)를 주기적으로 조회.
2. **Scheduler (스케줄러):** - 실적 발표: 10분 단위 (장중) / 30분 단위 (장외)
   - 보호예수: 1일 1회 (자정)
3. **Database (저장소):** 수집된 비정형/정형 데이터를 구조화하여 저장.
4. **API Server:** 프론트엔드 요청에 따라 날짜별/종목별 데이터를 필터링하여 반환.

### 2.2 기술 스택 제안 (Tech Stack)

- **Frontend:** Next.js (App Router) + Tailwind CSS
- **Backend (추천):** Python (FastAPI)
- **Backend (대안):** Node.js (NestJS)
- **Database:** Firebase Firestore
- **Infrastructure:** Vercel (FE), Railway/AWS Lambda (BE/Scheduler)

### 2.3 백엔드 선택 가이드 (Recommendation)

- **1순위: FastAPI + Firebase Admin SDK + APScheduler/Celery**
- **추천 이유:**
- Open DART/SEIBro 수집 로직은 데이터 파싱/크롤링 비중이 높아 Python 생태계가 유리함.
- 단일 언어로 수집기(배치)와 API를 함께 운영하기 쉬워 MVP 개발 속도가 빠름.
- 비동기 처리와 Swagger 기반 API 문서화를 기본 제공해 초기 운영 효율이 높음.

- **NestJS가 더 적합한 경우:**
- 팀이 TypeScript 중심이고 FE/BE 타입 공유를 강하게 원할 때.
- 복잡한 도메인 모듈 분리, DI 패턴 기반의 대규모 구조를 초기에 가져가야 할 때.

---

## 3. 데이터 저장소 설계 (Firestore Schema)

### 3.1 `stocks` 컬렉션 (종목 마스터)

기본적인 종목 정보를 담는 컬렉션입니다. 문서 ID는 종목코드(`005930`)를 사용합니다.

| Field         | Type      | Description  | Note                     |
| :------------ | :-------- | :----------- | :----------------------- |
| `code`        | string    | 종목코드     | 문서 ID와 동일           |
| `name`        | string    | 종목명       | 예: 삼성전자             |
| `market_type` | string    | 시장구분     | KOSPI, KOSDAQ            |
| `is_active`   | boolean   | 상장유지여부 | 상장폐지 시 false        |
| `updated_at`  | timestamp | 수정일       | 서버 타임스탬프 권장     |

### 3.2 `stock_events` 컬렉션 (이벤트 캘린더)

모든 일정(실적, 보호예수 등)을 통합 관리하는 핵심 컬렉션입니다.

| Field          | Type      | Description | Note                                                     |
| :------------- | :-------- | :---------- | :------------------------------------------------------- |
| `id`           | string    | 문서 ID     | 예: `005930_2024-03-15_LOCKUP_RELEASE`                   |
| `stock_code`   | string    | 종목코드    | `stocks/{code}` 참조용 필드                              |
| `event_type`   | string    | 이벤트 타입 | `EARNINGS_ACT`, `LOCKUP_RELEASE`                         |
| `event_date`   | string    | 이벤트 날짜 | `YYYY-MM-DD` 형식 (쿼리 단순화를 위해 date string 사용)  |
| `title`        | string    | 이벤트 제목 | 예: 4분기 잠정실적 발표                                  |
| `data_payload` | map       | 상세 데이터 | 이벤트별 상이한 데이터 저장 (아래 참조)                  |
| `created_at`   | timestamp | 생성일      | 서버 타임스탬프 권장                                     |

### 3.3 Firestore 인덱스 권장

- 복합 인덱스: `(event_date ASC, event_type ASC)`
- 복합 인덱스: `(stock_code ASC, event_date DESC)`
- 필요 시 `event_month`(예: `2024-03`) 파생 필드 추가로 월간 조회 단순화

#### `data_payload` 예시 (map)

**A. 실적 발표 (Earnings)**

```json
{
  "quarter": "4Q",
  "year": 2024,
  "revenue": 1000000000,
  "operating_profit": 50000000,
  "net_income": 30000000,
  "yoY": 15.5,
  "source_url": "[http://dart.fss.or.kr/](http://dart.fss.or.kr/)..."
}
```

**B. 보호예수 해제 (Lock-up Release)**

```json
{
  "release_shares": 500000,
  "total_shares_ratio": 5.2,
  "holder_name": "벤처캐피탈A",
  "reason": "IPO 의무보유"
}
```

---

## 4. 데이터 수집 명세 (Data Ingestion Spec)

### 4.1 실적 발표 (Earnings)

- **Source:** Open DART API
- **Endpoint:** `https://opendart.fss.or.kr/api/list.json`
- **Collection Logic:**

1. **주기:** 10분 간격 (API Rate Limit 고려)
2. **파라미터:** `bgn_de` (Today), `end_de` (Today), `pblntf_detail_ty` (공시유형)
3. **Target Keywords:**

- "매출액또는손익구조30%(대규모법인은15%)이상변동"
- "연결재무제표기준영업(잠정)실적(공정공시)"

- **Action:** - 신규 공시 발견 시 `stock_events/{stock_code}_{event_date}_{event_type}` 문서로 upsert.
- (Optional) 사용자에게 즉시 알림 발송 로직 트리거.

### 4.2 보호예수 해제 (Lock-up)

- **Source:** SEIBro (증권정보포털) 웹 크롤링 또는 공공데이터포털 API
- **Target Page:** [주식] > [의무보유] > [의무보유해제현황]
- **Collection Logic:**

1. **주기:** 매일 자정 (1일 1회)
2. **범위:** `현재 날짜` ~ `+3개월` (미리 캘린더에 표시하기 위함)
3. **수집 항목:** 종목명, 해제일자, 해제주식수, 총 발행주식수 대비 비율

- **Action:**
- `(종목코드, 해제일자)` 기반 문서 ID로 중복 방지하여 `stock_events`에 upsert.

---

## 5. API 명세 (Client Interface)

### 5.1 캘린더 월별 조회

- **Method:** `GET`
- **Path:** `/api/events/calendar`
- **Query Params:**
- `year`: (Number) 2024
- `month`: (Number) 3
- `types`: (String) earnings,lockup (옵션)

- **Response:**

```json
[
  {
    "date": "2024-03-15",
    "events": [
      {
        "id": "evt_12345",
        "code": "005930",
        "name": "삼성전자",
        "type": "LOCKUP_RELEASE",
        "detail": { "ratio": 3.5, "shares": 500000 }
      }
    ]
  }
]
```

### 5.2 종목별 상세 조회

- **Method:** `GET`
- **Path:** `/api/stocks/:code/events`
- **Response:** 해당 종목의 과거 실적 발표 이력 및 다가올 보호예수 일정 리스트.

---

## 6. 개발 로드맵 (Milestones)

1. **Phase 1 (환경 구축):** - Open DART API 키 발급.

- Firebase 프로젝트 생성 및 Firestore 컬렉션/인덱스 설계.
- Firestore 보안 규칙(읽기 전용 API 서버 경유) 초안 작성.

2. **Phase 2 (수집기 개발):**

- Python 스크립트로 '삼성전자' 공시 가져오기 테스트.
- SEIBro 크롤러 프로토타입 작성.

3. **Phase 3 (API 개발):**

- 수집된 데이터를 조회하는 REST API 구축.

4. **Phase 4 (UI 구현):**

- Next.js + Tailwind CSS + Calendar 라이브러리 연동.
- API 연결 및 데이터 시각화.

```

```
