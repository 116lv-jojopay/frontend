![JoJoPay](https://raw.githubusercontent.com/116lv-jojopay/.github/main/profile/assets/header.svg)

# JoJoPay · Frontend

일반 상품 구매와 정기 구독을 지원하는 결제 중심 커머스 플랫폼의 **frontend 포트폴리오 분리본**입니다.

[Project Overview](https://github.com/116lv-jojopay) · [Backend](https://github.com/116lv-jojopay/backend) · [Frontend](https://github.com/116lv-jojopay/frontend) · [Original Project](https://github.com/pcb2002/Commerce-payment-system-JoJoPay)

## 프로젝트와 내 역할

포인트 API와 환불 도메인, PortOne V2 인프라 클라이언트를 구현했습니다. 환불의 외부 API 호출과 DB 트랜잭션 분리, 포인트 동시성 처리, 관련 테스트와 프론트엔드 구현에도 참여했습니다.

[포인트 API #29](https://github.com/pcb2002/Commerce-payment-system-JoJoPay/pull/29) · [환불 도메인 #83](https://github.com/pcb2002/Commerce-payment-system-JoJoPay/pull/83) · [트랜잭션·동시성 개선 #95](https://github.com/pcb2002/Commerce-payment-system-JoJoPay/pull/95)

## 기술 구성

`Java 17` `Spring Boot` `MySQL` `PortOne V2` `React`

위 기술은 프로젝트 전체 구성입니다. 이 저장소에는 frontend 부분을 담았습니다.

## 로컬 실행

Node.js 24를 권장합니다.

```bash
npm ci
npm run dev
```

`.env.example`을 `.env.local`로 복사하고 로컬 백엔드 주소와 필요한 공개 결제 설정을 채워주세요.

화면의 실제 API 기능에는 백엔드와 데이터베이스 등 원본 실행 조건이 필요합니다. 기존 팀의 운영 서버나 결제 키를 자동으로 연결하지 않습니다.

## 원본과 변경 범위

- [원본·저작자·분리 이력](provenance/README.md)
- [기준 커밋과 경로 정보](provenance/source.json)
- [원본 → 분리 커밋 대응표](provenance/commit-map.txt)
- [원본 기여자](https://github.com/pcb2002/Commerce-payment-system-JoJoPay/graphs/contributors) · [116Lv의 PR](https://github.com/pcb2002/Commerce-payment-system-JoJoPay/pulls?q=is%3Apr+author%3A116Lv)

팀 개발 당시 이슈·PR·리뷰는 원본에 남아 있습니다. 종료 후 진행한 경로 분리와 문서 정비는 당시 팀 성과와 구분합니다. 기존 팀의 배포 Actions는 이 저장소에서 실행되지 않습니다.

검증 범위와 결과는 [VALIDATION.md](VALIDATION.md)에 기록합니다.
