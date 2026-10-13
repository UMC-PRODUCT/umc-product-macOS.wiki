> [AuthView](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Features/Auth/Presentation/Sources/Views/AuthView.swift) · [폼과 ViewModel](https://github.com/UMC-PRODUCT/umc-product-macOS/blob/develop/UMCDesk/Features/Auth/Presentation/Sources/AuthFormState.swift)

# 인증 UI와 디자인 확인

2026-10-13 소스 기준입니다. 앱의 첫 화면은 `AuthView`입니다. 로그인·회원가입 UI와 로컬 입력 상태를 구현했으며 인증 API·이메일 발송·계정 변경·업데이트 설치는 아직 연결하지 않았습니다. 화면에 표시되는 성공·오류는 실제 서버 처리 결과가 아닙니다.

## 화면과 상태

| 묶음 | 구현한 UI |
| --- | --- |
| 로그인 | 카카오·Apple·Google·이메일 선택, 이메일 입력, 인증·회원 확인과 실패·오프라인·세션 만료 |
| 회원가입 | 이름·닉네임·이메일 인증·학교·비밀번호·약관 동의와 가입 결과 |
| 계정 연결 | 챌린저 코드 입력·확인·오류·승인 대기·완료 |
| 비밀번호 | 이메일 확인, 새 비밀번호·확인 입력과 변경 완료 |
| 앱·계정 상태 | 점검, 업데이트 단계·실패, 로그아웃·회원 탈퇴 확인 |

`AuthViewModel`과 `AuthFormState`는 `@Observable`로 관리합니다. 회원가입은 필수 입력, 이메일 확인 상태, 숫자·특수문자를 포함한 8자 이상 비밀번호와 일치 여부, 두 필수 동의를 확인합니다. 이는 현재 화면의 입력 규칙이며 서버 계약을 대신하지 않습니다. 학교 선택과 약관·문의 안내도 UI 확인 단계입니다.

기본 창은 1440×960, 최소 크기는 1040×720입니다. 왼쪽 브랜드 패널은 화면이 Dark여도 Light를 유지하고 오른쪽 내용은 창 크기에 맞춰 스크롤합니다. 전환과 체크박스는 동작 줄이기 설정을 반영합니다.

## Debug와 프리배포 미리보기

다음 도구는 `#if DEBUG || UMC_PRERELEASE`에 포함됩니다. 일반 Release에는 표시하지 않습니다.

| 도구 | 확인 내용 |
| --- | --- |
| 화면 모드 | 시스템·Light·Dark 비교 |
| 타이포그래피 조절 | Pretendard 글자 크기·굵기·자간·줄높이 비교, 적용 켜기·끄기와 기본값 복원 |
| 흐름 미리보기 | 로그인·계정 확인·업데이트의 성공·오류·재시도 흐름 |
| 시안 갤러리 | Figma 프레임별 입력·포커스·오류 상태로 직접 이동 |

미리보기의 이메일 인증번호는 `123456`입니다. 타이포그래피 조절값은 화면을 이동해도 유지되며 앱을 종료하면 기본값으로 돌아갑니다. 디자인 토큰이나 사용자 설정 파일을 변경하지 않습니다. 시안 갤러리는 자동 전환을 멈춘 상태로 화면을 표시합니다.

프로젝트 생성 시 `TUIST_PRERELEASE=1`을 전달하면 `UMC_PRERELEASE` 컴파일 조건을 추가합니다. `prerelease/<version>/<build>` 브랜치의 Makefile·Cloud 스크립트도 이 값을 설정합니다. Figma 프레임 ID로 시작할 때는 앱 실행 인자 `--auth-preview 633:12320`을 사용할 수 있습니다.

## 디자인과 검증 근거

디자인 기준은 [UMC Mac OS Figma](https://www.figma.com/design/kM8a1siXgusAVRRgyUZ15U/UMC-Mac-OS)와 [디자인 시스템](https://github.com/UMC-PRODUCT/umc-product-macOS/wiki/Design-System-Reference)입니다. Figma의 Variables·모드 상속과 `Login/Left Panel`의 Light 고정을 함께 확인합니다.

```sh
make test SCHEME=AuthPresentation CODE_SIGNING_ALLOWED=NO
make test SCHEME=CoreDesignSystem CODE_SIGNING_ALLOWED=NO
```

인증 테스트는 입력 보존·인증 상태 초기화·필수 입력·미리보기 취소·재시도·화면 범위와 브랜드 패널의 Light 고정을 다룹니다. 디자인 시스템 테스트는 색상 모드, 번들 폰트, 줄높이·자간과 미리보기 적용을 확인합니다. 테스트 소스는 [AuthPresentation/Tests](https://github.com/UMC-PRODUCT/umc-product-macOS/tree/develop/UMCDesk/Features/Auth/Presentation/Tests)와 [Core/DesignSystem/Tests](https://github.com/UMC-PRODUCT/umc-product-macOS/tree/develop/UMCDesk/Core/DesignSystem/Tests)에 있습니다.
