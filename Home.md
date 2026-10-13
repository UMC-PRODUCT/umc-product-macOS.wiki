<div align="center">

<img src="https://raw.githubusercontent.com/wiki/UMC-PRODUCT/umc-product-macOS/assets/umc-logo.png" width="128" alt="UMC 로고">

# UMC Desk

공지와 대화, 프로젝트 작업을 Mac에서 이어가는 UMC 워크스페이스

</div>

## 현재 구현 상태

2026-10-13 소스 기준입니다. macOS 26 · Swift 6 · Tuist 4.208.0을 사용하며 앱과 디렉터리의 기술 식별자는 `UMCDesk`, 앱 버전은 `0.0.1`입니다.

앱은 `AuthView`로 시작합니다. 로그인 방법 선택, 이메일 로그인·회원가입·비밀번호 재설정, 챌린저 코드와 계정·업데이트 상태 화면을 구현했습니다. 현재 인증 화면은 입력과 화면 전환을 확인하는 UI 단계이며 로그인·회원가입 API, 이메일 발송, 실제 업데이트 설치는 연결하지 않았습니다. 자세한 범위는 [인증 UI와 디자인 확인](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Auth-UI)을 참고하세요.

| 구성 | 구현 상태 |
| --- | --- |
| 모듈·DI | 7개 Core, 7개 Feature의 Domain·Data·Presentation과 앱 조합 루트 구성 |
| 네트워크·세션 | Aquila·AquilaMoya·Moya 연결, Keychain 토큰 저장, 갱신·세션 초기화 기반 |
| 디자인 시스템 | Figma Light·Dark 색상, Pretendard 타이포그래피, 간격·반경, 공통 체크박스 |
| 개발·프리배포 확인 | 화면 모드, 타이포그래피, 시안 갤러리와 성공·오류 흐름 미리보기 |
| 배포 | Xcode Cloud 공증 앱을 DMG로 만들어 GitHub Pre-release에 게시하는 자동화 코드 |
| 제품 기능 | Home·Notice·Activity·Community·Matching·ProjectWorkspace는 모듈 골격 단계 |

배포 코드의 존재와 실제 배포 성공은 구분합니다. 개별 빌드 결과와 다운로드 파일은 [Actions](https://github.com/UMC-PRODUCT/umc-product-macOS/actions)와 [Releases](https://github.com/UMC-PRODUCT/umc-product-macOS/releases)에서 확인하세요.

## 개발 시작과 문서

[개발 시작](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development) → [환경 설정](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Configuration) → [모듈 구조](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Module-Structure) 순서로 읽으면 됩니다.

| 문서 | 내용 |
| --- | --- |
| [개발 가이드](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Development-Guide) | 빌드·테스트와 개발 규약 |
| [인증 UI와 디자인 확인](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Auth-UI) | 인증 화면의 구현 범위와 미리보기 |
| [디자인 시스템](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Design-System-Reference) | 색상·글꼴·간격·체크박스 |
| [배포·설치](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Distribution-Xcode-Cloud-DMG) | 프리배포 브랜치, Cloud 공증과 DMG 게시 |
| [기획·설계](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Product-Docs) | 제품 방향과 기능별 설계·계획 기록 |
| [서버 문서](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Server-Docs) | 서버 전달용 제안 명세 |
| [Apple 레퍼런스](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Apple-Reference) | Apple 프레임워크 가이드와 스킬팩 |

개발 규약의 기준은 저장소의 [AGENTS.md](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/dd2bf658235eab89cbe6636f2caad5d88d372d7b/AGENTS.md)와 `docs/Codex/`입니다. UI 기준은 [UMC Mac OS Figma](https://www.figma.com/design/kM8a1siXgusAVRRgyUZ15U/UMC-Mac-OS)의 최신 Variables와 화면입니다. 기획 문서에 적힌 기능이나 과거 검증 결과는 현재 구현 완료를 뜻하지 않습니다.
