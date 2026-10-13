> [원본 개발 가이드](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/dd2bf658235eab89cbe6636f2caad5d88d372d7b/UMCDesk/MAKEFILE_GUIDE.md) · [Makefile](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Makefile)

# 개발 시작

2026-10-13 소스 기준입니다. macOS 26 SDK를 포함한 Xcode, Swift 6, [mise](https://mise.jdx.dev/)가 필요합니다. Tuist는 `UMCDesk/mise.toml`에서 `4.208.0`으로 고정합니다.

## 첫 실행

저장소 루트에서 실행합니다. 루트 Makefile은 `UMCDesk/Makefile`로 명령과 변수 값을 전달합니다.

```sh
make bootstrap
make install
make generate
make open
```

`make open`은 워크스페이스가 없으면 생성한 뒤 엽니다. 의존성 설치는 `make install`로 실행합니다. API를 연결하기 전에는 [환경 설정](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Configuration)을 확인하세요. 커밋된 `.invalid` 기본 주소로 비밀 설정 없이 생성·빌드할 수 있습니다.

앱을 실행하면 인증 UI가 열립니다. 인증 API 연결 상태와 확인 방법은 [인증 UI와 디자인 확인](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Auth-UI)을 참고하세요.

## 자주 쓰는 명령

| 명령 | 용도 |
| --- | --- |
| `make help` · `make doctor` | 명령 목록과 개발 환경 확인 |
| `make edit` · `make edit-project` | Tuist 매니페스트 편집·영구 편집 프로젝트 생성 |
| `make build` | Debug 앱 빌드 |
| `make build CONFIGURATION=Release` | Release 앱 빌드 |
| `make test` | UMCDesk 워크스페이스 테스트 |
| `make test SCHEME=AuthPresentation` | 인증 화면·폼 테스트 |
| `make test SCHEME=CoreDesignSystem` | 색상·타이포그래피 테스트 |
| `make test-network` | CoreNetwork의 Aquila 연동·토큰 테스트 |
| `make pick` · `make test-pick` | 스킴을 골라 빌드·테스트 |
| `make graph` | 모듈 그래프 생성. Graphviz 필요 |
| `make dmg-test` · `make dmg-release` | 로컬 내부 테스트 DMG·공증 DMG 생성 |

서명 없이 확인하려면 빌드·테스트에 `CODE_SIGNING_ALLOWED=NO`를 전달합니다. `AuthPresentation` 테스트는 기본 `UMCDesk` 워크스페이스 테스트 목록과 별도로 실행합니다. 생성된 Xcode 프로젝트 설정은 Tuist 매니페스트에 반영해야 유지됩니다.

프리배포 표시 기능은 프로젝트 생성 시 결정됩니다.

```sh
make generate TUIST_PRERELEASE=1
make build CONFIGURATION=Release CODE_SIGNING_ALLOWED=NO
```

일반 Release 상태로 돌아갈 때는 `make generate TUIST_PRERELEASE=0`을 다시 실행합니다. 배포 브랜치의 버전·빌드 번호 규칙과 Cloud 실행은 [배포·설치](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Distribution-Xcode-Cloud-DMG)를 참고하세요.

## CI와 정리

[Tuist CI](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/.github/workflows/tuist-ci.yml)는 `main`·`develop`의 push·PR에서 자동화 스크립트 테스트, 의존성 설치·생성, CoreNetwork·앱 테스트와 Release 빌드를 실행합니다. `TUIST_PRERELEASE=1`로 다시 생성해 CoreDesignSystem의 Release 테스트와 앱 빌드도 확인합니다.

```sh
node --test tools/tests/*.test.mjs
python3 -m unittest discover -s tools/tests -v
```

위 명령은 저장소 루트에서 실행합니다. 실제 macOS DMG 생성 검사까지 포함하려면 `make test-dmg`를 사용합니다.

`make clean`은 Tuist 생성물, `make clean-dd`는 로컬 빌드 데이터, `make reset`은 둘 다 정리합니다. 초기화 후에는 `make install`과 `make generate`를 다시 실행합니다. 원본 모듈과 비밀 설정 파일은 정리 대상에서 제외합니다.
