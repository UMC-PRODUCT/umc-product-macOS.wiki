# 모듈 구조

UMC Desk는 macOS 26을 대상으로 하는 Tuist 프로젝트입니다. 앱의 기술 식별자와 디렉터리 이름은 `UMCDesk`입니다.

<img src="https://raw.githubusercontent.com/wiki/UMC-PRODUCT/umc-product-macOS/assets/module-map.svg" width="100%" alt="UMC Desk의 모듈 구조. Presentation과 Data는 Domain에 의존하고 Data는 CoreNetwork를 통해 UMCNetworkKit을 사용합니다.">

## Feature와 Core

각 Feature는 **Domain · Data · Presentation**으로 나누고 앱의 `AppDependencies`에서 구현체를 주입합니다. Auth, Home, Notice, Activity, Community, Matching, ProjectWorkspace가 각각 독립된 Tuist 프로젝트입니다.

Foundation, Domain, Network, DI, Routing, DesignSystem, UIComponents는 여러 Feature에서 사용하는 Core 모듈입니다. Presentation과 Data는 Domain에 의존하고 Data는 CoreNetwork를 통해 서버와 통신합니다.

## 네트워크와 토큰 처리

UMC App에서 추출한 `UMCNetworkKit`은 Moya 타깃을 `NetworkClient` actor와 `URLSession`으로 연결하고 토큰 갱신을 처리합니다. Keychain 저장과 세션 초기화 연결은 `CoreNetwork`가 담당합니다.

현재는 모듈과 의존성 주입, 네트워크·토큰 처리 기반을 구성한 단계입니다. 앱 진입점은 `EmptyView`이며 화면과 디자인 시스템 구현은 디자인 확정 후 진행합니다.

[모듈 구현 계획](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Plan-macOS-Tuist-모듈-구현계획) · [개발 시작](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development) · [개발 가이드](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development-Guide)
