# 로컬 개발 · 트러블슈팅

## 1. 빌드 및 테스트

- **스택**: Java 21, Spring Boot `4.0.8`, Gradle Wrapper (`./gradlew`)
- **특이사항**: `build.gradle` 에 취약점 대응용 `tomcat.version`(`11.0.27`), `jackson-bom.version`(`3.1.7`), `jackson-2-bom.version`(`2.21.7`) 오버라이드가 있습니다.

```bash
# 전체 빌드 및 테스트
./gradlew build

# 테스트만 실행
./gradlew test

# 단일 테스트 클래스
./gradlew test --tests com.dh.auth.service.PhoneVerificationServiceTest
```

푸시 시 `.githooks/pre-push` 및 Claude 훅이 `scripts/verify.sh` 를 실행합니다.

---

## 2. 로컬 실행 (`application.yml` 환경변수)

`application-local.yml` 은 별도로 없으며 `src/main/resources/application.yml` 의 기본값이 클러스터 내부 DNS를 가리킵니다. 로컬 실행 시 아래 환경변수를 오버라이드하세요(실제 비밀값은 클러스터 Secret 참고).

| 환경변수 | 기본값 | 용도 |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | `postgres-service.customer...:5432/authdb` | PostgreSQL 연결 |
| `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET` | `keycloak-service.keycloak...`, `customer`, `auth-api-backend` | Keycloak Admin/Token 호출 |
| `KEYCLOAK_CUSTOMER_REALM_ISSUER` | `https://keycloak.posselect.com/realms/customer` | JWT issuer 기대값 |
| `ADMIN_STAFF_REALM_URL`, `ADMIN_STAFF_REALM_ISSUER` | `.../realms/staff` | 관리자 API(`staff` realm) 검증 |
| `SMS_API_KEY`, `SMS_API_SECRET`, `SMS_FROM_NUMBER` | - | Solapi SMS 발송 |
| `SMS_GUARD_PER_NUMBER_DAILY_LIMIT` | `5` | 번호당 일일 SMS 상한 |
| `SMS_GUARD_GLOBAL_DAILY_LIMIT`, `SMS_GUARD_GLOBAL_BURST_LIMIT` | `0` (끔) | 비상용 전역 SMS 차단 브레이크 |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | `smtp.gmail.com:587` | 인증/문의/비밀번호 재설정 메일 |

---

## 3. 자주 겪는 함정

1. **비-ASCII `X-User-Name` 헤더**: HTTP 헤더의 ISO-8859-1 제약 때문에 게이트웨이가 `X-User-Name` 을 UTF-8 URL 인코딩해서 전달합니다. `auth.api` 에서는 반드시 URL 디코딩해 사용해야 한글 이름이 깨지지 않습니다.
2. **소유자 키 원칙**: `PUT /api/auth/me` 로 이메일을 변경할 수 있으므로, 회원 소유자 식별·조회는 불변 UUID인 `keycloak_user_id` (`X-User-Id`)만 사용합니다.
3. **공개 엔드포인트 추가 시 게이트웨이 동시 등록**: 로그인 전 호출되는 `/api/auth/**` 경로를 추가하면 `gateway` 의 `JwtAuthenticationFilter.PUBLIC_EXACT_PATHS` 에도 반드시 함께 등록해야 302 로그인 리다이렉트에 걸리지 않습니다.
4. **`staff` realm 불일치**: `admin.staff-realm-issuer` 설정이 `product.api`, `order.api` 와 어긋나면 관리자 화면에서 특정 서비스 API만 `403` 이 발생합니다.
5. **로케일 폴백**: `spring.messages.fallback-to-system-locale: false` 로 고정되어 있어 미지원 로케일 요청 시 기본 한국어 번들로 응답합니다.
