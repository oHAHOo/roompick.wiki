# RoomPick

숙소와 실제 객실을 예약하고 결제하는 3인 팀 숙박 예약 서비스입니다.
관리자가 숙소와 객실을 등록·공개하면, 회원이 공개된 객실을 확인해 체크인·체크아웃 날짜를 선택하고 예약·결제·조회·취소할 수 있습니다.

> 현재 목표는 검색을 제외한 최소 MVP 검증입니다. **관리자 숙소·객실 등록 → 객실 확인 → 예약 → 결제 → 예약 확인·취소**로 이어지는 핵심 흐름을 먼저 검증한 뒤, 타임세일·선착순 특가·인기 숙소 캐싱 같은 후속 기능을 버전별로 확장했습니다.

<!-- TODO: 데모 GIF/스크린샷 또는 배포 URL 추가 (frontend/ 정적 데모 페이지 캡처 활용 가능) -->

## 핵심 흐름

```
[관리자] 숙소 등록 → 객실 등록 → 객실 공개(ACTIVE)
                                      │
                                      ▼
[회원] 객실 목록/상세 조회 → 예약 가능 여부 확인 → 예약 생성
                                      │
                                      ▼
              결제 준비 → 결제 성공/실패 → 예약 확정 / 점유 해제
                                      │
                                      ▼
                          예약 조회 · 취소
```

## 팀 및 담당 도메인

| 담당자 | GitHub | 담당 도메인 |
| --- | --- | --- |
| IMSUN9 | [@IMSUN9](https://github.com/IMSUN9) | 숙소, 객실, 예약, 전체 통합 |
| minjae123123 | [@minjae123123](https://github.com/minjae123123) | 결제, 관리자 기능 |
| oHAHOo | [@oHAHOo](https://github.com/oHAHOo) | 회원, 인증·인가, 보안 |

관리자 숙소·객실 등록은 minjae123123이 Controller·Facade·DTO를, IMSUN9이 소유한 Accommodation·Room Service를 통해 처리합니다. `ADMIN` 권한과 접근 제어는 oHAHOo가 담당합니다.

## 기술 스택

| 구분 | 스택 |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.5.14 |
| Build | Gradle 8.14.3 |
| Web/Data | Spring Web, Spring Data JPA, Spring Security, Validation |
| Database | MySQL 8.4 |
| Cache | Redis 7 |
| Search | Elasticsearch 8.18.1 |
| Messaging | Kafka 3.8.0 |
| Test | JUnit 5, H2, Testcontainers |
| Infra/CI-CD | AWS EC2 + RDS, GitHub Actions |

## 주요 기술적 특징

포트폴리오/리뷰 목적으로 눈여겨볼 만한 부분입니다. 각 항목의 설계 배경과 트레이드오프는 [[기술적 도전과 해결]] 페이지에서 자세히 다룹니다.

- 객실 단위 **비관적 락** 기반 예약 동시성 제어, `Idempotency-Key` 기반 예약 멱등성
- **선착순 특가**(`special_offers`) + **Kafka 대기열**(`waitlists`)로 처리 순서 보장
- 인기 숙소 **Redis 캐싱**(Cache-Aside, Single Flight, DB fallback)
- 타임세일(숙소 전체/객실 전용 할인)과 예약 가격 스냅샷 연동
- Mock 결제 실패 시 예약 점유 자동 해제
- 타임세일·특가·대기열 만료 스케줄러의 전용 스레드 실행 격리

## 문서 둘러보기

이 위키는 저장소를 처음 보는 사람을 위한 요약입니다. 세부 스펙은 저장소의 `docs/`가 원본입니다.

- **아키텍처 개요** → [[Architecture Overview]] · 저장소 [`docs/ARCHITECTURE.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/ARCHITECTURE.md)
- **기술적 도전과 해결** → [[기술적 도전과 해결]]
- **API 명세** → [`docs/API_SPEC_MEMBER.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/API_SPEC_MEMBER.md) / [`API_SPEC_OWNER.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/API_SPEC_OWNER.md) / [`API_SPEC_ADMIN.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/API_SPEC_ADMIN.md) / [`API_SPEC_PAYMENT.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/API_SPEC_PAYMENT.md)
- **ERD** → [`docs/ERD.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/ERD.md)
- **정책 문서**(도메인별 비즈니스 규칙·권한) → [`docs/policy/`](https://github.com/IMSUN9/roompick-backend/tree/develop/docs/policy)
- **배포** → [`docs/DEPLOYMENT.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/DEPLOYMENT.md)
- **트러블슈팅/회고** → [[Troubleshooting]]
