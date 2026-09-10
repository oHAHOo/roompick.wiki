# Architecture Overview

이 페이지는 RoomPick의 코드/인프라 구조를 처음 보는 사람을 위한 요약입니다. 계층 책임의 세부 규칙과 최신 패키지 목록은 저장소의 [`docs/ARCHITECTURE.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/ARCHITECTURE.md)가 원본입니다.

## 계층 구조

```text
HTTP 요청
  │
  ▼
Controller   요청 검증, DTO 변환, HTTP 응답 생성
  │
  ▼
Facade       여러 도메인 Service를 조합하는 유스케이스
  │
  ▼
Service      단일 도메인의 규칙과 트랜잭션 처리
  │
  ▼
Repository   영속성 접근
  │
  ▼
Database
```

단일 도메인 조회처럼 조합할 로직이 없는 경우에도 팀의 일관성을 위해 항상 Facade를 거칩니다. 트랜잭션은 Service 계층에서 시작합니다.

## 도메인 구조

`com.roompick.domain` 아래에 도메인별 패키지가 있고, 각 도메인은 필요할 때 `controller / facade / service / repository / entity / dto` 하위 패키지를 만듭니다(안 쓰는 빈 계층은 미리 만들지 않음).

| 도메인 | 역할 |
| --- | --- |
| member | 회원가입·로그인, JWT 발급/검증 |
| accommodation | 숙소 목록·상세·인기 숙소·주변 검색 |
| room | 객실 목록·상세·예약 가능 여부 확인 |
| place | Kakao Local API 기반 장소 후보 검색 |
| reservation | 예약 생성·조회·취소, 동시성 락, 멱등성 |
| payment | Mock 결제 준비·성공·실패 처리 |
| timesale | 타임세일 등록·상태 전이·가격 계산 |
| specialOffers | 선착순 특가 등록·점유(occupy) API |
| waitlist | 대기열 승계·만료 스케줄러 |
| admin.* | 관리자 숙소·객실·타임세일·특가 등록 |

`global` 패키지는 도메인에 속하지 않는 공통 관심사를 모읍니다: `security`(JWT 필터, SecurityConfig), `config.cache`(Redis CacheManager), `config.kafka`, `config.place`, `config.portone`, `config.s3`, `common.s3`(업로드·CloudFront invalidation).

## 인프라 토폴로지

AWS 계정 하나의 VPC(퍼블릭 서브넷)에 역할별로 분리한 EC2 3대, RDS, S3를 두는 구조입니다.

```text
Client ──┬─▶ S3 (정적 웹사이트 호스팅) ── 프론트엔드(HTML/JS/CSS) 서빙
         │
         └─▶ Internet Gateway
                   │
      ┌────────────┼───────────────────────────┐
      ▼            ▼                            ▼
  EC2 #1         EC2 #2                      EC2 #3 (모니터링)
  Spring Boot     Spring Boot 8080            Prometheus 9090
  8080            + Redis 6379                Grafana 3000
  - Kafka         - 회원/숙소/예약/결제/특가    Kafka 9092
    Consumer        API 서버                  - 특가 선점 요청 순서 보장
    전용          - Kafka Producer 실행        - 결제 완료 후속 처리
                  - 스케줄러(타임세일/특가/       (알림 발송)
                    대기열 만료)               - Prometheus가 Actuator
                  - Redis: JWT 블랙리스트,        지표 수집 → Grafana 시각화
                    인기 숙소 랭킹/조회 캐싱
      │            │
      └─────┬──────┘
            ▼
     RDS MySQL 3306

  S3 + CloudFront ── 숙소·객실 이미지 원본 저장, 캐싱 배포
```

- API 서버(Producer+스케줄러+Redis)와 Kafka Consumer를 별도 EC2로 분리했고, Kafka 브로커 자체는 모니터링 EC2에서 함께 운영합니다.
- 프론트엔드 정적 파일과 숙소·객실 이미지는 서로 다른 S3 버킷을 사용합니다(전자는 S3 정적 웹사이트 호스팅 엔드포인트로 직접 서빙, 후자는 CloudFront로 캐싱 배포).
- Elasticsearch는 주변 숙소 검색에서 MySQL Bounding Box 방식의 대안으로 선택적으로 사용합니다.
- 배포 절차와 보안그룹 설정 세부 사항은 [`docs/DEPLOYMENT.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/DEPLOYMENT.md), 모니터링 스택 선택 배경은 [`docs/monitoring/MONITORING_DECISION.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/monitoring/MONITORING_DECISION.md)를 참고합니다.

## CI/CD

```text
IntelliJ → GitHub → GitHub Actions(GitHub 호스팅 러너)
                        │
                        ├─ GHCR에 Docker 이미지 push
                        ├─ EC2에 컨테이너 교체·배포
                        └─ Claude Code(AI Agent) 연동 — 이슈 트리아지·구현 지원
```

## 외부 연동

| 연동 대상 | 용도 |
| --- | --- |
| Kakao Map REST API | 키워드 장소 검색, 위도·경도 조회 |
| PortOne | 결제 검증, 결제 식별자 연동 |

## 핵심 설계 포인트

- **예약 가능 여부 판단**: 별도 재고 테이블 없이, 활성 예약의 날짜 구간이 겹치는지로 판단합니다(`기존 체크인 < 요청 체크아웃 AND 기존 체크아웃 > 요청 체크인`). 취소된 예약은 검사에서 제외합니다.
- **동시 예약 방지**: 객실 단위 비관적 락(`PESSIMISTIC_WRITE`)으로 동일 객실 중복 예약을 막고, `Idempotency-Key`로 동일 회원의 중복 요청을 처리합니다.
- **선착순 특가 처리 순서 보장**: Kafka 파티션 기반 대기열(`waitlists`)로 동시 요청의 처리 순서를 보장합니다.

각 항목의 설계 배경, 검토했던 대안, 트레이드오프는 [[기술적 도전과 해결]] 페이지에서 더 자세히 다룹니다. 원본 문서는 [`docs/RESERVATION_CONCURRENCY.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/RESERVATION_CONCURRENCY.md), [`docs/RESERVATION_IDEMPOTENCY.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/RESERVATION_IDEMPOTENCY.md), [`docs/RESERVATION_QUEUE_BACKGROUND.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/RESERVATION_QUEUE_BACKGROUND.md)입니다.

## 관련 문서

- [[Home]]
- [[기술적 도전과 해결]]
- 저장소 [`docs/ARCHITECTURE.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/ARCHITECTURE.md)
- 저장소 [`docs/ERD.md`](https://github.com/IMSUN9/roompick-backend/blob/develop/docs/ERD.md)
