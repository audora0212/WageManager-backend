# PayCheck ERD (Entity Relationship Diagram)

근무 일정을 등록할 때는 `Contract`와 `WorkRecord`, 기록을 정정할 때는 `CorrectionRequest`를 함께 보면 됩니다. 급여 계산 과정은 [급여 정산 규칙](SALARY_CALCULATION_POLICY.md)에 정리했습니다.

## 엔티티 관계도

```mermaid
erDiagram
    User ||--o| Employer : "is_a"
    User ||--o| Worker : "is_a"
    User ||--o| UserSettings : "has"

    Employer ||--o{ Workplace : "owns"
    Workplace ||--o{ WorkerContract : "has"
    Worker ||--o{ WorkerContract : "works_under"

    WorkerContract ||--o{ WorkRecord : "has"
    WorkerContract ||--o{ Salary : "generates"
    WorkerContract ||--o{ WeeklyAllowance : "has"

    WeeklyAllowance ||--o{ WorkRecord : "includes"

    WorkRecord ||--o{ CorrectionRequest : "can_request"

    Salary ||--|| Payment : "paid_through"

    User ||--o{ Notification : "receives"

    User {
        bigint id PK
        string kakao_id UK "카카오 소셜 ID"
        string name "이름"
        string phone "전화번호"
        enum user_type "USER_TYPE(EMPLOYER, WORKER)"
        string profile_image_url "프로필 이미지 URL"
        datetime created_at
        datetime updated_at
    }

    Employer {
        bigint id PK
        bigint user_id FK "User ID"
        string phone "전화번호"
        datetime created_at
        datetime updated_at
    }

    Worker {
        bigint id PK
        bigint user_id FK "User ID"
        string worker_code UK "근로자 고유 6자리 코드"
        string bank_name "은행명"
        string account_number "계좌번호 (암호화)"
        datetime created_at
        datetime updated_at
    }

    Workplace {
        bigint id PK
        bigint employer_id FK "Employer ID"
        string business_number UK "사업자등록번호"
        string business_name "사업장명"
        string name "지점명/별칭"
        string address "주소"
        string color_code "캘린더 색상 코드 (#RRGGBB)"
        boolean is_less_than_five_employees "5인 미만 사업장 여부"
        boolean is_active "활성화 상태"
        datetime created_at
        datetime updated_at
    }

    WorkerContract {
        bigint id PK
        bigint workplace_id FK "Workplace ID"
        bigint worker_id FK "Worker ID"
        decimal hourly_wage "시급"
        string work_schedules "근무 스케줄 (JSON: [{dayOfWeek, startTime, endTime}, ...])"
        date contract_start_date "계약 시작일"
        date contract_end_date "계약 종료일 (nullable)"
        int payment_day "급여 지급일(매월 N일)"
        enum payroll_deduction_type "급여공제유형 (FREELANCER, PART_TIME_NONE 등)"
        boolean is_active "활성화 상태"
        datetime created_at
        datetime updated_at
    }

    WorkRecord {
        bigint id PK
        bigint contract_id FK "WorkerContract ID"
        bigint weekly_allowance_id FK "WeeklyAllowance ID"
        date work_date "근무 날짜"
        time start_time "시작 시간"
        time end_time "종료 시간"
        int break_minutes "휴식 시간 (분)"
        int total_work_minutes "실제 근무 시간 (분)"
        decimal total_hours "총 근무 시간"
        decimal regular_hours "일반 근무 시간"
        decimal night_hours "야간 근무 시간"
        decimal holiday_hours "휴일 근무 시간"
        decimal base_salary "당일 기본급"
        decimal night_salary "당일 야간수당"
        decimal holiday_salary "당일 휴일수당"
        decimal total_salary "당일 총급여"
        enum status "STATUS(SCHEDULED, COMPLETED, DELETED)"
        boolean is_modified "수정 여부"
        string memo "메모"
        datetime created_at
        datetime updated_at
    }

    WeeklyAllowance {
        bigint id PK
        bigint contract_id FK "WorkerContract ID"
        decimal total_work_hours "주간 총 근무 시간"
        decimal weekly_paid_leave_amount "주휴수당 금액"
        decimal overtime_hours "연장근로 시간 (주 40시간 초과)"
        decimal overtime_amount "연장수당 금액"
        datetime created_at
        datetime updated_at
    }

    CorrectionRequest {
        bigint id PK
        enum type "TYPE(CREATE, UPDATE, DELETE)"
        bigint work_record_id FK "WorkRecord ID (UPDATE/DELETE용, nullable)"
        bigint contract_id FK "WorkerContract ID (CREATE용, nullable)"
        bigint requester_id FK "User ID (요청자)"
        date original_work_date "원본 근무 날짜 (UPDATE/DELETE용)"
        time original_start_time "원본 시작 시간 (UPDATE/DELETE용)"
        time original_end_time "원본 종료 시간 (UPDATE/DELETE용)"
        date requested_work_date "요청 근무 날짜"
        time requested_start_time "요청 시작 시간"
        time requested_end_time "요청 종료 시간"
        int requested_break_minutes "요청 휴식시간 (분)"
        string requested_memo "요청 메모"
        enum status "STATUS(PENDING, APPROVED, REJECTED)"
        bigint reviewer_id FK "User ID (검토자, nullable)"
        datetime reviewed_at "검토 일시"
        datetime created_at
        datetime updated_at
    }

    Salary {
        bigint id PK
        bigint contract_id FK "WorkerContract ID"
        int year "연도"
        int month "월"
        decimal total_work_hours "총 근무 시간"
        decimal base_pay "기본급"
        decimal overtime_pay "연장 수당"
        decimal night_pay "야간 수당"
        decimal holiday_pay "휴일 수당"
        decimal total_gross_pay "총 지급액(세전)"
        decimal four_major_insurance "4대 보험 (국민연금+건강보험+고용보험+산재보험)"
        decimal income_tax "소득세"
        decimal local_income_tax "지방소득세"
        decimal total_deduction "총 공제액"
        decimal net_pay "실수령액"
        date payment_due_date "지급 예정일"
        datetime created_at
        datetime updated_at
    }

    Payment {
        bigint id PK
        bigint salary_id FK UK "Salary ID (1:1 관계)"
        enum payment_method "METHOD(TOSS_DEEP_LINK, BANK_TRANSFER, CASH)"
        enum status "STATUS(PENDING, COMPLETED, FAILED)"
        datetime payment_date "송금 일시"
        string transaction_id "거래 ID"
        string failure_reason "실패 사유"
        datetime created_at
        datetime updated_at
    }

    Notification {
        bigint id PK
        bigint user_id FK "User ID"
        enum type "TYPE(SCHEDULE_CREATED, CORRECTION_REQUEST, CORRECTION_RESPONSE, PAYMENT_SUCCESS 등)"
        string title "제목"
        enum action_type "ACTION_TYPE(NONE, VIEW_WORK_RECORD, VIEW_CORRECTION 등)"
        string action_data "액션 데이터 (JSON 형식)"
        boolean is_read "읽음 여부"
        datetime read_at "읽은 일시"
        datetime created_at
    }

    UserSettings {
        bigint id PK
        bigint user_id FK "User ID"
        boolean notification_enabled "알림 활성화"
        boolean push_enabled "푸시 알림"
        boolean email_enabled "이메일 알림"
        boolean sms_enabled "SMS 알림"
        boolean schedule_change_alert_enabled "일정 변경 알림"
        boolean payment_alert_enabled "송금 알림"
        boolean correction_request_alert_enabled "정정 요청 알림"
        datetime created_at
        datetime updated_at
    }
```

## 엔티티 설명

### 1. User (사용자)

카카오 로그인에 쓰는 ID와 이름, 전화번호, 프로필 이미지 URL은 고용주와 근로자가 공통으로 사용하는 `User`에 저장합니다. `user_type`으로 고용주(`EMPLOYER`)와 근로자(`WORKER`)를 구분합니다.

### 2. Employer (고용주)

`User`를 상속하며 고용주 정보를 따로 관리합니다. `phone`은 고용주가 운영하는 모든 사업장에서 공통으로 쓰는 연락처입니다.

### 3. Worker (근로자)

`User`를 상속하며 근로자마다 고유한 6자리 코드(`worker_code`)를 자동으로 생성합니다.

급여를 받을 은행과 계좌번호를 등록하면 서버가 이 정보로 토스 딥링크를 생성합니다. 계좌번호는 AES-256으로 암호화해 저장하도록 설계했습니다.

### 4. Workplace (사업장)

고용주 한 명이 여러 사업장을 등록할 수 있습니다. 사업장의 유효성은 사업자등록번호로 확인합니다.

| 필드 | 용도 |
| --- | --- |
| `business_name` | 법인명 등 사업장 이름 |
| `name` | 홍대점, 강남점 같은 지점명이나 별칭 |
| `color_code` | 캘린더에서 사업장을 구분하는 색상 |
| `is_less_than_five_employees` | 5인 미만 사업장 여부. 4대 보험 가입 의무를 구분할 때 사용 |

### 5. WorkerContract (근로 계약)

사업장과 근로자가 맺은 계약별로 시급, 근무 요일, 급여 지급일, 공제 유형을 저장합니다.

`work_schedules`는 요일별로 근무 시작 시각과 종료 시각을 담는 JSON 배열입니다. `dayOfWeek`는 월요일(1)부터 일요일(7)까지의 값이며, 요일마다 근무 시간을 다르게 지정할 수 있습니다.

`[{"dayOfWeek": 1, "startTime": "09:00", "endTime": "18:00"}, ...]`

급여 공제 방식은 `payroll_deduction_type`으로 구분합니다.

| 값 | 공제 항목 |
| --- | --- |
| `FREELANCER` | 소득세만 공제 (3.3%) |
| `PART_TIME_NONE` | 공제 없음 |
| `PART_TIME_TAX_ONLY` | 소득세만 공제 |
| `PART_TIME_TAX_AND_INSURANCE` | 소득세와 4대 보험 |

### 6. WorkRecord (근무 기록 및 일정)

`WorkSchedule`을 `WorkRecord`에 통합해 예정된 일정과 실제 근무 기록을 함께 관리합니다. 일정을 등록할 때는 `start_time`과 `end_time`에 예정 시간을 넣고, 실제 근무 시간이 달라지면 같은 필드를 수정합니다. 근무 전이든 후든 시간을 바꾸면 `is_modified`가 `true`로 바뀝니다.

| `status` 값 | 의미 |
| --- | --- |
| `SCHEDULED` | 근무 예정 |
| `COMPLETED` | 근무 완료 |
| `DELETED` | 삭제된 기록 (소프트 삭제) |

총 근무 시간은 근무 시작부터 종료까지의 시간에서 휴식 시간을 빼서 구합니다. 일반 근무, 야간 근무, 휴일 근무에 해당하는 시간도 각각 계산합니다.

| 필드 | 저장하는 값 |
| --- | --- |
| `break_minutes` | 휴식 시간 (분) |
| `total_work_minutes` | 실제 근무 시간 (분) |
| `total_hours` | 휴식 시간을 뺀 총 근무 시간 (시간) |
| `base_salary` | 당일 기본급 |
| `night_salary` | 당일 야간수당 |
| `holiday_salary` | 당일 휴일수당 |
| `total_salary` | 당일 총급여 |
| `weekly_allowance_id` | 이 기록을 집계하는 `WeeklyAllowance`의 ID |

**연장수당(overtime)은 `WeeklyAllowance`에서 주 단위로 계산합니다.**

### 7. WeeklyAllowance (주간 수당)

한 주의 `WorkRecord`를 모두 모아 주휴수당과 연장수당을 계산합니다. `WeeklyAllowance`와 `WorkRecord`는 1:N 관계입니다.

| 필드 | 집계 기준과 계산식 |
| --- | --- |
| `total_work_hours` | 해당 주의 `WorkRecord`에 기록된 근무 시간의 합 |
| `weekly_paid_leave_amount` | 주 15시간 이상 근무하면 지급하는 주휴수당. (1주 소정근로 시간 / 40) × 8 × 시급 |
| `overtime_hours` | 주 40시간을 초과한 연장근로 시간 |
| `overtime_amount` | 연장수당. 초과 시간 × 기본시급 × 1.5 |

### 8. CorrectionRequest (정정 요청)

근로자가 근무 기록의 생성, 수정, 삭제를 요청하면 고용주가 승인하거나 반려합니다. 요청 유형(`type`)에 따라 참조할 대상이 달라집니다.

| 유형 | 요청 내용 | 참조 대상 |
| --- | --- | --- |
| `CREATE` | 근무 기록 생성 | 기존 `workRecord`가 없어 `contract_id`로 계약 참조 |
| `UPDATE` | 근무 기록 수정 | `work_record_id`로 기존 근무 기록 참조 |
| `DELETE` | 근무 기록 삭제 | `work_record_id`로 기존 근무 기록 참조 |

기존 기록을 정정할 때는 요청 시점의 값(`original_*`)과 근로자가 요청한 값(`requested_*`)을 따로 저장합니다. 승인 후 근무 기록이 바뀌어도 변경 전후를 비교할 수 있습니다.

### 9. Salary (급여)

월별 정산 내역에 총 근무 시간(`total_work_hours`), 기본급, 수당, 4대 보험과 세금 공제액을 기록합니다.

`DeductionCalculator`는 `PayrollDeductionType` enum의 4가지 공제 유형에 따라 보험료와 세금을 자동으로 계산합니다. 국민연금, 건강보험, 고용보험, 산재보험의 합계는 `four_major_insurance`에, 지방소득세는 `local_income_tax`에 저장합니다.

### 10. Payment (송금)

토스 딥링크, 계좌이체 등으로 급여를 송금한 내역과 상태를 기록합니다. 송금 상태는 대기(`PENDING`), 완료(`COMPLETED`), 실패(`FAILED`)로 구분합니다.

매일 자정에 `PaymentAutoFailScheduler`가 지급 예정일(`payment_due_date`)이 지난 송금 건을 확인합니다. 이때까지 `PENDING`인 건은 `FAILED`로 변경합니다.

### 11. Notification (알림)

사용자별로 받은 알림을 저장합니다. `type`은 알림이 발생한 이유를 나타냅니다.

| 구분 | 알림 유형 |
| --- | --- |
| 근무 일정 | `SCHEDULE_CREATED`, `SCHEDULE_APPROVAL_REQUEST`, `SCHEDULE_APPROVED`, `SCHEDULE_REJECTED`, `SCHEDULE_DELETED` |
| 정정 요청 | `CORRECTION_REQUEST`, `CORRECTION_RESPONSE` |
| 급여 송금 | `PAYMENT_SUCCESS`, `PAYMENT_FAILED` |

사용자가 알림을 누르면 `action_type`에 따라 동작합니다. 상세 화면을 열 때 필요한 ID 등은 `action_data`에 JSON으로 저장합니다.

| `action_type` 예시 | 동작 | `action_data` 예시 |
| --- | --- | --- |
| `NONE` | 별도 동작 없음 | — |
| `VIEW_WORK_RECORD` | 근무 기록 상세 보기 | `{"workRecordId": 123}` |
| `VIEW_CORRECTION` | 정정 요청 상세 보기 | `{"correctionRequestId": 456}` |

### 12. UserSettings (사용자 설정)

사용자별 알림 수신 여부를 저장합니다. 푸시, 이메일, SMS를 각각 켜거나 끌 수 있고, 일정 변경이나 송금 등 알림 유형별로도 수신 여부를 설정할 수 있습니다.

## 주요 관계

| 엔티티 | 관계 | 설명 |
| --- | --- | --- |
| `User`와 `Employer`, `Worker` | 상속 | Single Table 또는 Joined |
| `User` → `UserSettings` | 1:1 | 사용자별 알림 설정 |
| `Employer` → `Workplace` | 1:N | 고용주가 운영하는 사업장 |
| `Workplace` ↔ `Worker` | N:M | `WorkerContract`로 사업장과 근로자를 연결 |
| `WorkerContract` → `WorkRecord`, `Salary`, `WeeklyAllowance` | 각각 1:N | 계약별 근무 기록, 월 급여, 주간 수당 |
| `WeeklyAllowance` → `WorkRecord` | 1:N | 한 주의 근무 기록을 집계 |
| `WorkRecord` → `CorrectionRequest` | 1:N | 근무 기록별 정정 요청 |
| `Salary` ↔ `Payment` | 1:1 | 급여별 송금 내역 |

## 화면별 데이터 사용 방식

### 고용주 화면

| 기능 | 데이터 처리 |
| --- | --- |
| 주간 및 월간 캘린더 | `WorkRecord`의 상태(`SCHEDULED`, `COMPLETED`)와 수정 여부(`is_modified`) 표시 |
| 근무지별 색상 | `Workplace.color_code`로 사업장 구분 |
| 근무 일정 등록 | `WorkRecord`를 `SCHEDULED` 상태로 생성 |
| 근무 일정 수정 | 시간을 바꾸면 `is_modified`를 `true`로 설정 |
| 월급 관리 | `Salary`에서 월별 급여 조회 |
| 근무 통계 | `Salary`의 `year`와 `month`를 기준으로 집계 |

### 근로자 화면

| 기능 | 데이터 처리 |
| --- | --- |
| 근무 일정 확인 | `WorkRecord`를 `status`별로 필터링해 조회 |
| 근무 완료 | 근무 상태를 `COMPLETED`로 변경 |
| 수정 요청 | 근무 날짜, 시작 시각, 종료 시각, 정정 사유를 담아 `CorrectionRequest` 생성. 승인 시 `is_modified`를 `true`로 변경 |
| 월별 급여 통계 | `Salary`의 월별 급여를 차트로 표시 |
| 알림 설정 | `UserSettings`에서 사용자별 수신 설정 관리 |

## 인덱스

| 엔티티 | 인덱스 대상 |
| --- | --- |
| `User` | `kakao_id` (UK), `user_type` |
| `Worker` | `worker_code` (UK), `user_id` |
| `Workplace` | `business_number` (UK), `employer_id`, `is_active` |
| `WorkerContract` | `workplace_id`, `worker_id`, `is_active` |
| `WorkRecord` | `contract_id`, `work_date`, `status` (이 순서로 복합 인덱스 구성) |
| `WeeklyAllowance` | `contract_id` |
| `CorrectionRequest` | `work_record_id`, `requester_id`, `status` |
| `Salary` | `contract_id`, 복합 인덱스 `(year, month)` |
| `Payment` | `salary_id`, `status` |
| `Notification` | `user_id`, `is_read`, `created_at` |
| `UserSettings` | `user_id` (UK) |

## 보안 설계

설계할 때 정한 보안 요구사항입니다.

- 급여 데이터와 계좌번호는 AES-256으로 암호화해 저장하도록 설계했습니다.
- 서버와 통신할 때는 HTTPS(TLS 1.3)를 사용합니다.
- JWT로 사용자를 인증하고 접근 권한을 확인합니다. 고용주는 본인이 운영하는 사업장 데이터에만, 근로자는 본인의 근무 기록에만 접근할 수 있습니다.
- 로그에 민감 정보를 남기지 않습니다. 이력 로그는 최소 1년간 보관합니다.

## API 설계

아래 표는 데이터 모델을 설계할 당시의 경로입니다. 구현하면서 [정정 요청 승인과 반려](../src/main/java/com/example/paycheck/api/correctionrequest/EmployerCorrectionRequestController.java#L58-L73)는 `/approve`와 `/reject`로 분리했습니다. [내 설정](../src/main/java/com/example/paycheck/api/settings/UserSettingsController.java#L15-L33)은 `/api/settings/me`에서 조회하고 수정합니다. 요청과 응답은 [API 명세](API_SPECIFICATION.md)에서 확인할 수 있습니다.

### 고용주 API

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /api/employer/workplaces` | 사업장 목록 조회 |
| `GET /api/employer/workplaces/{id}/workers` | 사업장별 근로자 조회 |
| `GET /api/employer/work-records?workplace_id={id}&year={year}&month={month}` | 사업장별 월간 캘린더 조회 |
| `POST /api/employer/work-records` | 근무 일정을 `SCHEDULED` 상태로 등록 |
| `PUT /api/employer/work-records/{id}` | 근무 시간을 수정하고 `is_modified`를 `true`로 설정 |
| `PUT /api/employer/work-records/{id}/complete` | 근무 완료 처리 (`SCHEDULED` → `COMPLETED`) |
| `GET /api/employer/salaries?workplace_id={id}&year={year}&month={month}` | 급여 관리 화면에서 사업장별 월 급여 조회 |
| `GET /api/employer/correction-requests` | 정정 요청 목록 조회 |
| `PUT /api/employer/correction-requests/{id}` | 정정 요청 승인 또는 반려. 승인하면 `is_modified`를 `true`로 설정 |

### 근로자 API

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /api/worker/work-records?year={year}&month={month}` | 월별 근무 일정과 기록 조회 |
| `PUT /api/worker/work-records/{id}/complete` | 근무 완료 처리 (`SCHEDULED` → `COMPLETED`) |
| `POST /api/worker/correction-requests` | 근무 완료 후 기록을 수정하기 위한 정정 요청 생성 |
| `GET /api/worker/salaries?year={year}` | 해당 연도의 월별 급여 통계 조회 |
| `GET /api/worker/payments` | 송금 내역 조회 |

### 공통 API

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /api/notifications` | 알림 목록 조회 |
| `PUT /api/notifications/{id}/read` | 선택한 알림을 읽음으로 표시 |
| `GET /api/user/settings` | 사용자 설정 조회 |
| `PUT /api/user/settings` | 사용자 설정 수정 |
