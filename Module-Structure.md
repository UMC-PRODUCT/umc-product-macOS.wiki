> [Workspace.swift](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Workspace.swift) · [Project.swift](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Project.swift) · [패키지 설정](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Tuist/Package.swift)

# 모듈 구조

2026-10-13 소스 기준입니다. `UMCDesk` 앱과 7개 Core, 7개 Feature 프로젝트를 Tuist로 관리합니다. 모든 타깃의 최소 지원 버전은 macOS 26입니다.

## 모듈과 의존성

| 구분 | 구성 |
| --- | --- |
| Core | Foundation(`UMCFoundation`), Domain, Network, DI, Routing, DesignSystem, UIComponents |
| Feature | Auth, Home, Notice, Activity, Community, Matching, ProjectWorkspace |
| Feature 내부 | 각 Feature의 Domain·Data·Presentation 정적 프레임워크 |
| 외부 패키지 | Aquila·AquilaMoya·Moya. Aquila revision은 Tuist 패키지 설정에 고정 |

Presentation과 Data는 Domain에 의존합니다. Data는 CoreNetwork를 사용하고 Presentation은 CoreRouting·CoreDesignSystem·CoreUIComponents를 사용합니다. Domain에서 Data나 네트워크 구현을 참조하지 않습니다.

앱의 [AppDependencies](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/UMCDesk/Sources/Composition/AppDependencies.swift)가 `DIContainer`, `UserSessionManager`, `KeychainTokenStore`, `NetworkClient`, `MoyaNetworkAdapter`를 구성합니다. 세션 초기화는 사용자 상태와 DI 캐시를 정리하며 앱에서 등록한 네트워크·토큰 저장 인스턴스를 공유합니다.

## 현재 구현 범위

AuthPresentation에는 인증 UI와 폼 상태, 미리보기·테스트가 있습니다. AuthDomain·AuthData와 나머지 Feature는 모듈 골격 단계이며 실제 인증 Repository·UseCase를 아직 연결하지 않았습니다. CoreRouting도 탐색 구현을 위한 경계만 둡니다.

CoreDesignSystem은 색상·Pretendard 타이포그래피·간격·반경을, CoreUIComponents는 공통 `UMCCheckboxStyle`을 제공합니다. [인증 UI](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Auth-UI)와 [디자인 시스템](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Design-System-Reference)에서 사용 범위를 확인할 수 있습니다.

## 네트워크와 세션

CoreNetwork의 `NetworkClient` actor는 Aquila를 감싸고 `MoyaNetworkAdapter`는 Moya 타깃을 AquilaMoya로 연결합니다. Keychain 저장, 앱의 토큰 갱신 계약과 오류 변환, 세션 초기화 연결은 CoreNetwork가 담당합니다. `make test-network`로 해당 모듈의 회귀 테스트를 실행합니다.

초기 구현 계획에 등장하는 로컬 `Packages/UMCNetworkKit` 추출 방식은 현재 의존성 구성이 아닙니다. [초기 모듈 계획](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Plan-macOS-Tuist-모듈-구현계획)은 당시 작업 기록으로 보존합니다.
