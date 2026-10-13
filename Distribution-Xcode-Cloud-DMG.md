> [배포 코드 가이드](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/dd2bf658235eab89cbe6636f2caad5d88d372d7b/tools/xcode-cloud/README.md) · [게시 워크플로](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/.github/workflows/publish-cloud-dmg.yml)

# 프리배포와 공증 DMG

2026-10-13 소스 기준입니다. 프리배포 브랜치를 푸시하면 Xcode Cloud의 공증 앱을 받아 DMG를 제작·서명·공증하고 GitHub Pre-release로 게시하는 자동화가 구현되어 있습니다. 실제 실행 결과와 공개 파일은 [Actions](https://github.com/UMC-PRODUCT/umc-product-macOS/actions/workflows/publish-cloud-dmg.yml)와 [Releases](https://github.com/UMC-PRODUCT/umc-product-macOS/releases)에서 확인합니다.

## 확인한 배포 상태

2026-10-13 확인 기준 최신 공개 Pre-release는 [0.0.1 빌드 6](https://github.com/UMC-PRODUCT/umc-product-macOS/releases/tag/v0.0.1-build.6)입니다. 해당 브랜치 `prerelease/0.0.1/6`의 [공증 DMG 게시 실행](https://github.com/UMC-PRODUCT/umc-product-macOS/actions/runs/38352229992)과 develop의 [Tuist CI 실행](https://github.com/UMC-PRODUCT/umc-product-macOS/actions/runs/38352046281)이 성공한 상태를 확인했습니다. 설치 사이트의 실제 화면·다운로드 동작은 이 문서 갱신에서 검증하지 않았습니다.

## 버전과 브랜치

프리배포는 검토·병합된 `origin/develop` 커밋에서 `prerelease/<앱버전>/<빌드번호>` 브랜치를 만들어 직접 푸시합니다. 별도 프리배포 PR은 만들지 않습니다.

| 항목 | 규칙 |
| --- | --- |
| 앱 버전 | `Settings+Recommended.swift`의 `MARKETING_VERSION`. 현재 `0.0.1` |
| 빌드 번호 | 양의 정수. 이미 게시한 번호·태그를 재사용하지 않음 |
| 브랜치 예시 | `prerelease/0.0.1/7` — 형식 예시이며 다음 번호를 예약하지 않음 |
| 태그 | `v<version>-build.<build>` |
| DMG | `UMC-Desk-<version>-build<build>.dmg` |
| 게시 자산 | 공증 DMG, `release.json`, 설치 안내 텍스트 |

Cloud의 실행 횟수와 앱 빌드 번호는 별개입니다. [ci_post_clone.sh](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/ci_scripts/ci_post_clone.sh)는 프리배포 브랜치의 버전이 소스와 같은지 확인하고 마지막 번호를 `TUIST_BUILD_NUMBER`로 전달합니다. `TUIST_PRERELEASE=1`도 설정해 Release 앱에 디자인 확인 도구를 포함합니다. 다른 Cloud 브랜치는 `CI_BUILD_NUMBER`를 사용합니다.

## 자동 게시 흐름

1. Xcode Cloud가 Release Archive를 빌드·서명·공증합니다. clone 후 스크립트가 고정 Tuist 설치, 패키지 설치와 프로젝트 생성을 수행합니다.
2. `publish-cloud-dmg.yml`은 브랜치 형식, 소스 커밋의 `origin/develop` 포함 여부와 기존 태그를 검사합니다.
3. [download_notarized.mjs](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/tools/xcode-cloud/download_notarized.mjs)가 해당 브랜치·소스 SHA·지정된 Pre-release Cloud 워크플로의 성공 실행을 최대 45분 기다립니다. `STAPLED_NOTARIZED_ARCHIVE`만 내려받습니다.
4. [package_cloud_dmg.py](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/tools/dmg/package_cloud_dmg.py)가 앱 식별자·버전·빌드 번호, arm64·x86_64, 각 아키텍처의 Developer ID 서명·팀·런타임·타임스탬프를 검사합니다. 기존 DMG 도구가 앱 티켓과 DMG 공증·티켓·Gatekeeper 평가를 확인합니다.
5. `release.json`과 릴리스 본문에 다운로드 URL·파일 크기·최소 macOS·SHA-256·소스 SHA·Cloud 실행 ID를 기록합니다.
6. 모든 자산을 draft Pre-release에 올린 뒤 공개합니다. 태그는 실제 빌드 소스 SHA를 가리킵니다.

이 흐름은 GitHub Actions에서 Cloud API를 조회합니다. 과거 설계의 완료 웹훅 수신 서버는 현재 게시 경로에 필요하지 않습니다. 초기 배포 설계는 [원본 설계 기록](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/dd2bf658235eab89cbe6636f2caad5d88d372d7b/docs/specs/배포_Xcode%20Cloud와%20공증%20DMG%20및%20설치%20사이트_설계.md)에서 확인할 수 있습니다.

## 필요한 설정

Xcode Cloud는 저장소·UMCDesk 워크스페이스·Pre-release 워크플로, Developer ID 배포와 앱 공증이 연결되어 있어야 합니다. Cloud 앱·워크플로 ID는 다운로드 스크립트의 허용 대상과 일치해야 합니다.

Actions에는 다음 이름의 암호화된 Repository Secret을 설정합니다. 실제 값을 문서·로그·릴리스 자산에 넣지 않습니다.

| 이름 | 용도 |
| --- | --- |
| `APPLE_KEY_ID` · `APPLE_ISSUER_ID` · `APPLE_PRIVATE_KEY` | App Store Connect API 조회와 공증 |
| `DEVELOPER_ID_P12_BASE64` · `DEVELOPER_ID_P12_PASSWORD` | DMG 서명용 Developer ID Application 인증서와 개인 키 |

워크플로는 임시 키체인을 만들고 완료·실패 후 키체인과 자격 증명 파일을 정리합니다. GitHub 게시에는 `contents: write` 권한의 `GITHUB_TOKEN`을 사용합니다.

## 확인과 실패 복구

기존 태그와 릴리스 자산은 덮어쓰지 않습니다. 실패해도 이전 공개 다운로드는 유지됩니다. 태그가 아직 게시되지 않았고 자동 실행을 놓쳤다면 Actions의 `workflow_dispatch`에 기존 프리배포 브랜치를 지정할 수 있습니다. draft가 남은 경우에는 먼저 내용을 확인합니다. 재실행으로 기존 태그를 교체할 수 없습니다.

공증 기록은 Actions artifact로 보존합니다. 로컬 점검은 저장소 루트에서 실행합니다.

```sh
node --test tools/tests/*.test.mjs
python3 -m unittest discover -s tools/tests -v
make test-dmg
```

설치 사이트 연동에 필요한 공개 데이터는 GitHub Release의 DMG와 `release.json`, 릴리스 본문의 같은 manifest입니다. API 환경과 앱 기능의 연결 여부는 공증 성공과 별도로 확인해야 합니다. 현재 인증 UI의 [구현 범위](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Auth-UI)를 참고하세요.
