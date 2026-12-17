# auth.api 위키

`auth.api`는 PosSelect 쇼핑몰의 **인증 어댑터 및 회원 도메인 서비스**입니다(Spring Boot `4.0.8` / Java 21 / PostgreSQL `authdb`).

## 핵심 역할

- **Keycloak 위임 인증 어댑터**: 자체 비밀번호 저장이나 JWT 서명 없이 Keycloak `customer` realm(`KeycloakClient`)에 회원가입·로그인(Direct Access Grant)·토큰 갱신·이메일 인증·소셜 OAuth 콜백·비밀번호 재설정을 위임합니다.
- **로컬 회원 도메인 소유**: Keycloak `sub`(`keycloak_user_id`)를 앵커로 하여 회원 등급·등급 고정, 휴대폰 SMS 본인인증 및 발송 가드, 배송지, 약관 동의, 회원 알림함, 1:1 고객 문의, 관리자 감사 로그를 관리합니다.

## 페이지

- [아키텍처 · 도메인 모델](Architecture-and-Domain) — Keycloak 위임 인증 시퀀스, 로컬 회원/등급/SMS 가드/알림/문의 도메인 구조
- [API 레퍼런스](API-Reference) — 인증·회원·배송지·등급·알림·문의·관리자·내부 API 전체 엔드포인트
- [DB 스키마 · Flyway 마이그레이션](Database-Schema-and-Migrations) — `authdb` Flyway `V1`~`V14` 테이블·인덱스·제약 요약
- [로컬 개발 · 트러블슈팅](Local-Development-and-Troubleshooting) — 환경변수, H2 테스트 vs Flyway 주의사항, `verify.sh`, 주요 함정

## 관련 링크

- 도메인 표준 용어/등급/상태값 기준: [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
- 위임 인증 결정 배경: [ADR-0002: 인증을 자체 구현 대신 Keycloak에 위임](https://github.com/lee-dohyun/gateway/wiki/Architecture-Decision-Records)
