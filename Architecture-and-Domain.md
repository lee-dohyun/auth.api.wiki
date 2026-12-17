# 아키텍처 · 도메인 모델

## 1. Keycloak 위임 인증 구조

`auth.api`는 신원(Identity)과 비밀번호를 직접 보관하지 않으며, JWT 서명·JWKS 노출도 수행하지 않습니다. 모든 로그인 세션의 토큰 발급은 Keycloak이 담당하고, 게이트웨이가 JWKS로 검증해 `X-User-*` 헤더를 주입합니다.

```mermaid
sequenceDiagram
    participant C as 브라우저 (customer.front)
    participant GW as Spring Cloud Gateway
    participant Auth as auth.api
    participant KC as Keycloak (customer realm)
    participant DB as PostgreSQL (authdb)

    C->>GW: POST /api/auth/login (이메일/비밀번호)
    GW->>Auth: 프록시 (PUBLIC_EXACT_PATHS)
    Auth->>KC: Direct Access Grant (auth-api-backend)
    KC-->>Auth: Access / Refresh Token
    Auth->>DB: members 행 조회 또는 온보딩 상태 확인
    Auth-->>C: ACCESS_TOKEN 쿠키 설정 (Domain=.posselect.com)

    C->>GW: 보호된 요청 (쿠키 포함)
    GW->>GW: JWKS 검증 후 X-User-Id / Email / Name 주입
    GW->>Auth: 헤더 포함 전달
```

- **소셜 로그인 & 온보딩**: `/api/auth/callback` 으로 OAuth 콜백 `redirect_uri` 를 정규화해 처리하고, 오류 시 `/auth/error` 로 보냅니다. 소셜 신규 회원은 `/api/auth/onboarding` 에서 약관 동의 및 휴대폰 인증을 마무리합니다.
- **관리자(`staff` realm) 토큰 분리**: `/api/admin/**` 엔드포인트는 고객용 `customer` realm이 아닌 `admin.staff-realm-url` / `admin.staff-realm-issuer` (`staff` realm) JWT를 별도로 검증합니다.

---

## 2. 로컬 회원 도메인 구성

도메인 용어와 상태·등급 정의의 단일 기준은 [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary) 입니다.

1. **회원 (`members`)**: `keycloak_user_id` (`X-User-Id`)가 불변 식별 키입니다. 마케팅 수신 동의, 현재 인증 휴대폰 번호(`current_phone_number`), 탈퇴 시각(`withdrawn_at`), 등급 고정(`grade_locked`, `grade_locked_until`)을 저장합니다.
2. **휴대폰 SMS 본인인증 및 발송 가드 (`PhoneVerificationService`)**:
   - Solapi 연동(`sms.provider: solapi`, 테스트 프로파일은 `mock`), 번호는 E.164 정규형으로 저장합니다.
   - `sms_send_logs` 를 기반으로 남용 방지 가드(`sms.guard.*`)를 적용합니다: 번호당 일일 상한 기본 `5`회, 전역 일일/버스트 상한은 평시 `0`(비활성, 비상 시 환경변수로 즉시 활성화)이며 Prometheus 메트릭으로 관측합니다.
3. **회원 등급 (`member_grades`, `member_grade_history`)**:
   - `MemberGradeRecalculationService` 가 `order.api` 구매 요약 등을 반영해 등급을 재계산하고 이력을 남깁니다.
   - 관리자는 `AdminMemberGradeController` 로 등급 기준(임계값·할인율)을 관리하고 특정 회원의 등급을 수동 조정·고정(`grade_locked`)할 수 있습니다.
4. **배송지 (`member_addresses`)**: 회원별 다중 배송지 및 기본 배송지(부분 유니크 인덱스) 관리.
5. **약관 (`agreements`, `agreement_articles`)**: 회원가입/온보딩 시 노출할 약관과 조항 조회.
6. **회원 알림함 (`notifications`)**: `InternalNotificationController` (`POST /internal/notifications`)로 `order.api` 등 내부 서비스가 알림(예: `ORDER_PAID`)을 적재하며, `dedup_key` 유니크 인덱스로 중복 적재를 방지합니다.
7. **1:1 고객 문의 (`customer_inquiries`)**: 회원의 문의 등록·목록/상세 조회, 관리자의 조회 및 답변 시 `InquiryNotificationService` 를 통한 알림/메일 발송.
8. **관리자 감사 로그 (`admin_audit_logs`)**: 관리자의 회원 삭제·등급 정책/수동 변경 행위를 `actor_sub`, `target_type`, `target_id` 기준으로 기록합니다.
