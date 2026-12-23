# Jibong Park · 박지봉

**iOS Engineer | Product Development**

Native iOS를 중심으로 사용자에게 필요한 기능을 설계하고, 앱 출시 이후에도 품질과 유지보수성을 개선하는 개발자입니다. 모바일에서 해결하기 어려운 문제는 웹과 서버까지 연결해 구현합니다.

- Swift, Objective-C, UIKit, SwiftUI 기반의 앱 개발 및 운영
- 레거시 구조 개선, 기능 단위 모듈화, 테스트 가능한 상태 관리
- 개인 서비스의 기획·개발·배포 및 운영, AI 코딩 도구를 활용한 구현과 검증

## Selected projects

| 프로젝트 | 주요 내용 | 직접 확인 |
| --- | --- | --- |
| **MemoryBox** | 일정·사진·여행 기록 앱. SwiftUI, TCA, Tuist, WidgetKit, App Group | [iOS 소스](https://github.com/jibongPark/ios_coupleapp) · [App Store](https://apps.apple.com/us/app/memorybox/id6744348057) |
| **바로계산기** | 생활·금융 등 8개 분야의 계산기 78개. 정적 웹 배포, 단위·E2E 테스트, 개인정보 입력값 보호 | [소스](https://github.com/bongworks/justcalc) · [서비스](https://calc.bongworks.co.kr/) |
| **MemoryBox API** | 여행·일정·사진 기록을 위한 REST API. 인증, 데이터 저장, API 문서화, 배포 자동화 | [서버 소스](https://github.com/jibongPark/memorybox_server) |

## Engineering notes

- **iOS / WidgetKit:** [MemoryBox의 위젯 스냅샷 구현](https://github.com/jibongPark/ios_coupleapp/commit/be2bf0bf9ce8047cca7f1a2d363232d900a4901b) — 앱과 위젯 사이의 파일 공유 및 TimelineProvider 연결. 공개 코드의 개발 기능으로, App Store 출시 기능과 구분합니다.
- **AI-assisted development:** [바로계산기 정확도 및 비교 UX 개선 PR](https://github.com/bongworks/justcalc/pull/14) — 계산 가정을 명확히 하고 입력 조건별 결과 비교, 단위·컴포넌트·E2E 회귀 테스트를 함께 보완한 작업입니다. Codex 협업 이력과 변경 코드가 남아 있습니다.

## Tech stack

| 영역 | 기술 |
| --- | --- |
| iOS | Swift, Objective-C, SwiftUI, UIKit, Combine, WidgetKit |
| Architecture & tooling | MVVM, Coordinator, TCA, Tuist, Swift Package Manager |
| Other platforms | Android (Java), Flutter, React / Next.js, Node.js / Express |
| Quality & delivery | Swift Testing, GitHub Actions, CI/CD, Firebase, Codex / Claude Code |

