# API 레퍼런스

`auth.api`의 모든 HTTP 엔드포인트는 `src/main/java/com/dh/auth/controller/` 기준입니다.

## 1. 인증 · 계정 (`AuthController`, `OnboardingController`, `PhoneController`, `AgreementController`)

게이트웨이 `PUBLIC_EXACT_PATHS` 에 등록된 공개 경로와 로그인 후 `Authorization` / `X-User-*` 헤더가 필요한 경로가 공존합니다.

| 메서드 | 경로 | 인증 | 설명 |
|---|---|---|---|
| `POST` | `/api/auth/signup` | 공개 | 회원가입 (Keycloak 생성 + 메일 인증 발송) |
| `POST` | `/api/auth/verify-email` | 공개 | 이메일 인증 토큰 검증 |
| `POST` | `/api/auth/resend-verification` | 공개 | 이메일 인증 메일 재발송 |
| `GET` | `/api/auth/callback` | 공개 | OAuth 콜백 `redirect_uri` 정규화 및 세션 쿠키 발급 |
| `POST` | `/api/auth/login` | 공개 | 로그인 (Keycloak Direct Access Grant) |
| `POST` | `/api/auth/refresh` | 공개 | Refresh Token으로 액세스 토큰 갱신 |
| `POST` | `/api/auth/find-id` | 공개 | 휴대폰 인증 기반 아이디(이메일) 찾기 |
| `POST` | `/api/auth/forgot-password` | 공개 | 비밀번호 재설정 메일 요청 |
| `POST` | `/api/auth/reset-password` | 공개 | 비밀번호 재설정 확정 |
| `POST` | `/api/auth/logout` | 공개 | 로그아웃 및 쿠키 만료 |
| `GET` | `/api/auth/me` | 회원 | 내 프로필 조회 (`Authorization` / `X-User-*`) |
| `PUT` | `/api/auth/me` | 회원 | 내 프로필 수정 (이메일/이름 등) |
| `DELETE` | `/api/auth/me` | 회원 | 회원 탈퇴 처리 (`withdrawn_at` 기록) |
| `GET` | `/api/auth/onboarding` | 회원 | 소셜 로그인 후 온보딩 필요 상태 조회 |
| `POST` | `/api/auth/onboarding` | 회원 | 온보딩 완료 (약관 동의·휴대폰 등록) |
| `POST` | `/api/auth/phone/send-otp` | 공개 | SMS OTP 발송 (발송 가드 적용) |
| `POST` | `/api/auth/phone/verify-otp` | 공개 | SMS OTP 검증 |
| `GET` | `/api/auth/agreements` | 공개 | 약관 및 조항 목록 조회 |

---

## 2. 배송지 · 등급 · 알림 · 1:1 문의 (회원)

| 컨트롤러 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| `MemberAddressController` | `GET` | `/api/auth/addresses` | 내 배송지 목록 조회 |
| `MemberAddressController` | `POST` | `/api/auth/addresses` | 배송지 등록 |
| `MemberAddressController` | `PUT` | `/api/auth/addresses/{addressId}` | 배송지 수정 |
| `MemberAddressController` | `DELETE` | `/api/auth/addresses/{addressId}` | 배송지 삭제 |
| `MemberAddressController` | `PUT` | `/api/auth/addresses/{addressId}/default` | 기본 배송지 설정 |
| `MyGradeController` | `GET` | `/api/auth/me/grade` | 내 회원 등급·할인율·다음 등급 기준 조회 |
| `NotificationController` | `GET` | `/api/auth/notifications` | 내 알림함 목록 조회 |
| `NotificationController` | `GET` | `/api/auth/notifications/unread-count` | 읽지 않은 알림 수 조회 |
| `NotificationController` | `POST` | `/api/auth/notifications/{id}/read` | 단건 읽음 처리 |
| `NotificationController` | `POST` | `/api/auth/notifications/read-all` | 전체 읽음 처리 |
| `InquiryController` | `POST` | `/api/inquiries` | 1:1 고객 문의 등록 |
| `InquiryController` | `GET` | `/api/inquiries/me` | 내 1:1 문의 목록 조회 |
| `InquiryController` | `GET` | `/api/inquiries/{id}` | 내 1:1 문의 상세 조회 |

---

## 3. 관리자 API (`staff` realm JWT 검증)

| 컨트롤러 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| `AdminMemberController` | `GET` | `/api/admin/members` | 회원 목록 검색/조회 |
| `AdminMemberController` | `DELETE` | `/api/admin/members/{keycloakUserId}` | 관리자 회원 강제 탈퇴/정리 |
| `AdminMemberGradeController` | `GET` | `/api/admin/member-grades` | 등급 정책 전체 조회 |
| `AdminMemberGradeController` | `POST` | `/api/admin/member-grades` | 등급 정책 생성 |
| `AdminMemberGradeController` | `PUT` | `/api/admin/member-grades/{code}` | 등급 정책 수정 |
| `AdminMemberGradeController` | `DELETE` | `/api/admin/member-grades/{code}` | 등급 정책 삭제 |
| `AdminMemberGradeController` | `GET` | `/api/admin/members/{keycloakUserId}/grade` | 특정 회원 등급·이력 조회 |
| `AdminMemberGradeController` | `PUT` | `/api/admin/members/{keycloakUserId}/grade` | 회원 등급 수동 조정 및 고정 |
| `AdminMemberGradeController` | `DELETE` | `/api/admin/members/{keycloakUserId}/grade/lock` | 회원 등급 고정 해제 |
| `AdminInquiryController` | `GET` | `/api/admin/inquiries` | 전체 고객 문의 목록 조회 |
| `AdminInquiryController` | `GET` | `/api/admin/inquiries/{id}` | 고객 문의 상세 조회 |
| `AdminInquiryController` | `PATCH` | `/api/admin/inquiries/{id}/answer` | 고객 문의 답변 등록 및 알림 발송 |

*(참고: 세부 요청/응답 DTO 필드는 `AdminInquiryController.java` 기준)*

---

## 4. 클러스터 내부 API (`/internal/**`)

게이트웨이를 통과하지 않고 클러스터 내부 서비스 간 DNS로 호출하는 엔드포인트입니다.

| 컨트롤러 | 메서드 | 경로 | 호출 주체 / 설명 |
|---|---|---|---|
| `InternalMemberGradeController` | `POST` | `/internal/member-grades/recalculate` | 등급 배치/이벤트 재계산 |
| `InternalMemberGradeController` | `GET` | `/internal/member-grades/members/{keycloakUserId}` | `order.api` 주문 생성 시 회원 등급·할인율 조회 |
| `InternalNotificationController` | `POST` | `/internal/notifications` | `order.api` 등에서 결제/상태 알림 적재 (dedup 지원) |
