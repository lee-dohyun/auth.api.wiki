# DB 스키마 · Flyway 마이그레이션

`auth.api`는 PostgreSQL `authdb` 를 사용하며 `spring.jpa.hibernate.ddl-auto: validate` + `spring.flyway.enabled: true` 로 운영됩니다. 마이그레이션 경로는 `src/main/resources/db/migration/` 입니다.

## 마이그레이션 이력 (`V1` ~ `V14`)

| 버전 | 파일명 | 주요 변경 내용 |
|---|---|---|
| `V1` | `V1__member_phone_grade.sql` | `members`, `member_grades`(기본 등급 부분 유니크 인덱스 `idx_member_grades_default`), `member_grade_history`, `phone_otp_attempts`, `phone_verifications` 생성 |
| `V2` | `V2__members_current_phone_number.sql` | `members.current_phone_number` 추가 및 유니크 인덱스 `uq_members_current_phone_number` |
| `V3` | `V3__member_addresses.sql` | `member_addresses` 테이블 및 기본 배송지 부분 유니크 인덱스 `idx_member_addresses_default` |
| `V4` | `V4__members_marketing_consent.sql` | `members` 마케팅 수신 동의 컬럼 추가 |
| `V5` | `V5__phone_numbers_e164.sql` | `members`, `phone_otp_attempts`, `phone_verifications` 전화번호 E.164 포맷 정규화 |
| `V6` | `V6__create_agreements_table.sql` | `agreements`, `agreement_articles` 테이블 생성 |
| `V7` | `V7__alter_agreements_id_to_bigint.sql` | `agreements`·`agreement_articles` PK `BIGINT` 전환 (체크섬 규칙 준수를 위해 신규 버전으로 수정) |
| `V8` | `V8__member_grade_thresholds.sql` | `member_grades` 승급 기준 임계값 컬럼 추가 |
| `V9` | `V9__sms_send_logs.sql` | `sms_send_logs` 및 발송 가드 조회 인덱스(`phone_number, sent_at` / `sent_at`) |
| `V10` | `V10__members_withdrawn_at.sql` | `members.withdrawn_at` 탈퇴 일시 추가 |
| `V11` | `V11__notifications.sql` | `notifications` 테이블, `uq_notifications_public_id`, 중복 방지 `uq_notifications_member_dedup`, 목록 인덱스 |
| `V12` | `V12__members_grade_lock.sql` | `members.grade_locked`, `grade_locked_until` 및 CHECK 제약 `ck_members_grade_lock_until` |
| `V13` | `V13__admin_audit_logs.sql` | `admin_audit_logs` 테이블 및 시점/대상/행위자 인덱스 |
| `V14` | `V14__customer_inquiries.sql` | `customer_inquiries` 테이블 및 사용자별/상태별 조회 인덱스 |

## 스키마 변경 규칙

1. **이미 배포된 `V*__*.sql` 파일 수정 금지**: Flyway 체크섬 불일치로 파드가 부팅을 거부합니다(`V7` 이 그 사례). 항상 새 버전을 뒤에 추가합니다.
2. **버전 번호 선점 확인**: push 직전 `git fetch && git ls-tree origin/main src/main/resources/db/migration/` 으로 최신 버전 번호를 확인합니다.
3. **테스트 프로파일 한계**: 단위/H2 테스트는 `flyway.enabled: false` + `create-drop` 으로 동작하므로 마이그레이션 누락을 잡지 못합니다. 엔티티 변경 시 SQL 파일 포함 여부를 반드시 직접 확인합니다.
