<div align="center">
  <img src="https://raw.githubusercontent.com/pickip-lab/.github/main/profile/assets/pickip-icon.png" width="112" height="112" alt="PICKIP 로고" />
  <h1>PICKIP</h1>
  <p><strong>Pick it, Keep it.</strong></p>
  <p>중요한 대화에 이모지를 더하고, 나만의 보관함에 간직하세요.</p>
  <p>
    <a href="https://pickip-web.vercel.app/">웹에서 시작하기</a>
    &nbsp;·&nbsp;
    <a href="https://pickip-web.vercel.app/#downloads">Android 테스트 앱 설치</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/pickip-lab/pickip-backend/tree/main/docs/adr">설계 결정 기록</a>
  </p>
</div>

---

## 대화는 흘러가도, 중요한 메시지는 남도록

PICKIP은 **Slack · Discord · Mattermost의 메시지를 이모지 반응으로 수집하고 분류하는 개인 보관함**입니다. 여러 채널에 흩어진 결정 사항, 아이디어, 이슈, 참고 자료를 웹과 앱에서 다시 찾아볼 수 있게 만듭니다.

1. **연결하기** — 카카오 계정으로 시작하고 메시지를 모을 플랫폼을 연결합니다.
2. **골라 두기** — 이모지와 분류 규칙을 설정하고, 남겨 둘 메시지에 반응을 추가합니다.
3. **다시 꺼내 보기** — 플랫폼·분류별로 보관함을 둘러보고 원문을 열거나 분류를 수정합니다.

## 프로젝트

| 저장소 | 역할 | 주요 기술 |
| --- | --- | --- |
| [pickip-backend](https://github.com/pickip-lab/pickip-backend) | 인증, 플랫폼 연결, 이벤트 수신·메시지 수집, 보관함 API | Java 21, Spring Boot, PostgreSQL, Flyway |
| [pickip-web](https://github.com/pickip-lab/pickip-web) | 서비스 소개, 시작 가이드, 웹 보관함 | React, TypeScript, Vite, TanStack Query |
| [pickip-app](https://github.com/pickip-lab/pickip-app) | Android·iOS 클라이언트 | React Native, Expo, Expo Router, TypeScript |
| [pickip-design](https://github.com/pickip-lab/pickip-design) | 브랜드 자산, 웹·앱 화면 시안과 반응형 프로토타입 | HTML, CSS, JavaScript |

웹과 앱은 각각 독립된 저장소에서 관리하며, 같은 백엔드 API를 사용합니다. 디자인 저장소는 화면과 사용 흐름을 검토하는 프로토타입입니다.

## 구현과 설계

- **사용자별 수집 권한** — 워크스페이스의 앱 설치와 개인 계정의 연결을 구분해 다른 사용자의 메시지가 섞이지 않게 합니다.
- **플랫폼별 차이 격리** — 소셜 로그인과 외부 메신저의 인증·이벤트 처리 방식을 제공자별로 나누고, 수집 이후에는 공통 흐름을 사용합니다.
- **이벤트 중복과 실패 처리** — 중복 수신, 일시적인 외부 API 오류, 연결 해제·복구를 고려해 메시지를 처리합니다.
- **결정의 근거 기록** — 인증 전략, 설치와 연결의 경계, 플랫폼별 이벤트 처리에 대한 선택과 제약을 ADR로 남깁니다.

[아키텍처 결정 기록](https://github.com/pickip-lab/pickip-backend/tree/main/docs/adr) · [백엔드 API·연동 문서](https://github.com/pickip-lab/pickip-backend#documentation) · [웹 시작 가이드](https://github.com/pickip-lab/pickip-web/blob/main/docs/onboarding.md)

## 사용자 피드백으로 개선하기

MVP를 실제로 사용한 사용자의 의견을 바탕으로 가입 흐름과 화면 사용성을 개선하고 있습니다. 접수한 피드백, 원인 조사, 변경 PR, 검증 결과를 함께 기록합니다.

[사용자 피드백 개선 기록](https://github.com/pickip-lab/.github/tree/main/docs/user-feedback) · [1차 개선 (2026-12-22)](https://github.com/pickip-lab/.github/blob/main/docs/user-feedback/2026-12-22-round-01.md)

## 지금 사용하기

- **웹** — [pickip-web.vercel.app](https://pickip-web.vercel.app/)에서 사용할 수 있습니다.
- **Android** — [다운로드 페이지](https://pickip-web.vercel.app/#downloads)에서 테스트 APK를 직접 설치할 수 있습니다. 새 버전은 같은 페이지에서 내려받아 업데이트합니다.
- **iOS** — 클라이언트 코드는 앱 저장소에서 관리하며, 배포는 준비 중입니다.

Android는 초기 테스트 배포 단계입니다. 실제 기기와 로그인 흐름의 확인 범위는 [릴리스 안내](https://github.com/pickip-lab/pickip-web/releases)에서 확인할 수 있습니다.
