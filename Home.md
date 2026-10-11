<div align="center">

<img src="https://raw.githubusercontent.com/wiki/UMC-PRODUCT/umc-product-macOS/assets/umc-logo.png" width="128" alt="UMC 로고">

# UMC Desk

공지와 대화, 프로젝트 작업을 Mac에서 이어가는 UMC 워크스페이스

</div>

## 시작하기

[빌드·실행](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development) → [환경 설정](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Configuration) → [모듈 구조](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Module-Structure) 순서로 읽으면 개발을 시작할 수 있습니다.

## 문서 안내

| 분류 | 내용 |
|:---|:---|
| [개발 가이드](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development-Guide) | 빌드·테스트·환경 설정, 아키텍처·네트워크·코딩·Git 규약 |
| [기획·설계](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Product-Docs) | PRD, 앱·기능 설계, 구현 계획 |
| [배포·설치](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Distribution-Xcode-Cloud-DMG) | Xcode Cloud·공증 DMG·GitHub Pre-release·설치 사이트 연결 |
| [서버 문서](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Server-Docs) | 서버 전달용 명세 |
| [Apple 레퍼런스](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Apple-Reference) | 프레임워크 가이드, 스킬팩과 개별 reference |

## 현재 개발 상태

macOS 26 · Swift 6 · Tuist 4.208.0을 사용합니다. 프로젝트의 기술 식별자와 디렉터리 이름은 `UMCDesk`입니다.

Tuist 모듈과 의존성 주입, 네트워크·토큰 처리 기반을 구성했습니다. 앱 진입점은 `EmptyView`이며 화면과 디자인 시스템 구현은 디자인 확정 후 진행합니다.

<img src="https://raw.githubusercontent.com/wiki/UMC-PRODUCT/umc-product-macOS/assets/module-map.svg" width="100%" alt="UMC Desk의 Feature·Core·네트워크 모듈 구조">

UMC App에서 추출한 `UMCNetworkKit`은 Moya 타깃을 `NetworkClient` actor와 `URLSession`으로 연결하고 토큰 갱신을 처리합니다. Keychain 저장과 세션 초기화 연결은 `CoreNetwork`가 담당합니다.

## 문서 기준

저장소의 Markdown 문서를 주제별 위키 페이지로 정리했습니다. 각 페이지 상단의 원본 링크에서 변경 이력을 확인할 수 있습니다.

공통 규약과 Apple 레퍼런스에는 iOS 템플릿 설명도 포함되어 있습니다. 현재 macOS 환경과 모듈 구성은 빌드·실행 가이드와 모듈 구현 계획을 기준으로 확인하세요.

[소스 저장소](https://github.com/UMC-PRODUCT/umc-product-macOS)
