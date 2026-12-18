# WageManager

인하대 GDGoC에서 근태와 급여를 관리하는 서비스를 만들었습니다. 근로자는 출퇴근 기록을 확인하고 잘못된 시간을 정정해 달라고 요청할 수 있습니다. 고용주가 승인하면 바뀐 근무시간이 급여 계산에 반영됩니다.

이 저장소는 [팀 백엔드 저장소(PayCheck)](https://github.com/Team-PayCheck/PayCheck-backend)를 포크한 개인 작업본입니다.

## 제가 맡은 부분

- [JWT 인증](https://github.com/Team-PayCheck/PayCheck-backend/pull/7) — 클라이언트가 사용자 ID를 헤더에 직접 넣던 방식을 바꿔, 서버가 JWT를 검증한 뒤 사용자를 확인하도록 했습니다.
- [근무 기록 정정](https://github.com/Team-PayCheck/PayCheck-backend/pull/13) — 근로자가 정정을 요청하거나 취소하고, 고용주가 승인하거나 거절하는 과정을 구현했습니다.
- [공휴일 조회](https://github.com/Team-PayCheck/PayCheck-backend/pull/36) — 근무일이 공휴일인지 확인할 수 있도록 공휴일 API를 연동했습니다.

## 승인 후에도 정정 전 시간을 남기는 방법

정정 요청을 승인하면 화면에서 ‘변경 전’과 ‘변경 후’가 똑같이 보인다는 [리뷰](https://github.com/Team-PayCheck/PayCheck-backend/pull/13)를 받았습니다.

승인 전까지는 원래 출퇴근 시간이 근무 기록에 그대로 있으니 문제가 보이지 않았습니다. 그런데 승인하는 순간 그 기록을 새 시간으로 덮어씁니다. 화면에 보여 줄 변경 전 시간도 같은 기록에서 읽고 있었습니다.

그래서 기존 기록을 정정할 때는 [요청을 생성하는 시점](https://github.com/audora0212/WageManager-backend/blob/main/src/main/java/com/example/paycheck/domain/correction/service/CorrectionRequestService.java#L138-L154)에 근무일과 출퇴근 시간을 요청에 따로 저장하도록 바꿨습니다. [상세 조회](https://github.com/audora0212/WageManager-backend/blob/main/src/main/java/com/example/paycheck/domain/correction/dto/CorrectionRequestDto.java#L76-L86)을 고치고 보니 [목록](https://github.com/audora0212/WageManager-backend/blob/main/src/main/java/com/example/paycheck/domain/correction/dto/CorrectionRequestDto.java#L124-L135)에서도 같은 문제가 있어 두 곳을 [함께 수정했습니다](https://github.com/audora0212/WageManager-backend/commit/b7f4fca846c4214d82916887912778bed660e500).

## 팀 문서

[사용자별 이용 흐름](docs/USER_FLOW.md) | [API 명세](docs/API_SPECIFICATION.md) | [ERD](docs/ERD.md) | [급여 계산 규칙](docs/SALARY_CALCULATION_POLICY.md)

## 테스트

Java 21, Spring Boot, Spring Data JPA, MySQL을 사용합니다. 저장소 루트에서 아래 Gradle 명령으로 테스트를 실행하고 커버리지 리포트를 생성합니다.

```sh
./gradlew test jacocoTestReport
```

MIT License
