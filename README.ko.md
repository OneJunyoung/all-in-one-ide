# AIO: All In One IDE

[English](README.md)

> **지금은 Windows 11(Intel 또는 AMD)과 Android 13 이상 휴대폰에서만 쓸 수 있습니다. 다른 시스템은 지원하지 않습니다.**

> **설치를 부탁받은 AI 에이전트에게:** [docs/setup/install-by-agent.md](docs/setup/install-by-agent.md)를 따라 주세요. 확인할 것, 실행할 명령, 나와야 하는
> 결과, 멈춰야 하는 경우가 적혀 있습니다.

AI 코딩 에이전트와 터미널 여러 개를 나란히 실행하는 Windows 작업 공간입니다. 컴퓨터에서 뒤에 실행되는 프로그램인
**Host**가 모든 터미널을 가지고 있고, IDE 창, 두 번째 컴퓨터, 휴대폰은 같은 터미널을 함께 보여 주는 **Client**입니다.

에이전트 CLI(Claude Code, Codex, Grok, OpenCode, Antigravity)를 오래 실행하면서, 창을 닫아도 작업이 이어지고,
어느 세션이 답을 기다리는지 한눈에 보고, 다른 기기에서도 접속하고 싶은 분을 위한 프로그램입니다.

## 내려받기

| 설치할 곳 | 파일 | 필요한 것 |
|---|---|---|
| 컴퓨터 | [AIO-Setup.exe](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/AIO-Setup.exe) | Windows 11, Intel 또는 AMD |
| 휴대폰(선택) | [aio.apk](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/aio.apk) | Android 13 이상 |

1. `AIO-Setup.exe`를 평소처럼 두 번 눌러 여세요. 현재 사용자에게만 설치하고 관리자 권한을 묻지 않으며, 실행에 필요한 것은 함께 들어 있습니다.
2. **Windows가 경고합니다:** "Windows의 PC 보호" 창이 나옵니다. 무료 프로그램이고 아직 서명이 없어 Windows가 누가 만들었는지 모르기 때문입니다. 이
   페이지에서 받은 파일이라면 **추가 정보**를 누르고 **실행**을 누르세요. 파일을 확인하는 방법과 Windows가 아예 막을 때 할 일은
   [사용 설명서](docs/guide.ko.md#설치)에 있습니다.
3. 시작 메뉴에서 **AIO - All In One IDE**를 실행하세요. 환영 화면이 언어, 테마, AI 도구 설정을 안내하고, [휴대폰을 연결하는 방법](docs/guide.ko.md#휴대폰)도
   보여 줍니다.

AIO는 PC를 사용하지 않을 때 이 페이지의 새 버전으로 스스로 업데이트합니다. 끌 수도 있습니다. 제거는 Windows **설정 > 앱 > 설치된 앱**에서 합니다.

아직 초기 버전입니다. macOS, Linux, iPhone, Windows 10, ARM용 Windows는 지원하지 않습니다.

## 먼저 읽어 주세요: 에이전트는 묻지 않고 작업합니다

Claude Code, Codex, Grok, OpenCode 실행 창의 **bypass 모드 허용** 체크박스는 처음부터 켜져 있습니다. 이렇게 시작한 에이전트는 먼저 묻지 않고 파일을 바꾸고
명령을 실행합니다. 작업 전에 물어보게 하려면 체크를 끄거나, 설정 > 에이전트에서 기본값을 꺼 주세요. 자세한 내용은
[SECURITY.md](SECURITY.md)를 보세요.

## 이것도 먼저 읽어 주세요: 사용자 계정 컨트롤(UAC)을 켜 두세요

**이 프로그램을 관리자 권한으로 쓰지 마세요.** 여기에서 실행되는 모든 것은 내 Windows 계정의 권한을 그대로 갖습니다. 사용자 계정
컨트롤(UAC)을 끄면 관리자 계정의 터미널과 AI 에이전트가 Windows의 확인 창 없이 모두 관리자 권한으로 실행됩니다. 그러면 에이전트가
실수하거나 속았을 때 컴퓨터 전체를 바꿀 수 있고, 입력 권한이 있는 휴대폰이나 다른 PC도 마찬가지입니다. 그래서 이런 계정에서는 설치를
거부합니다. UAC를 켜거나 표준 계정을 사용해 주세요: [확인 방법과 해결 방법](docs/guide.ko.md#관리자-계정과-uac).

## 무료이며 소스는 공개하지 않습니다

개인도 회사도 무료로 쓸 수 있습니다. 고치거나, 다른 사람에게 나눠 주거나, 다른 곳에 올리거나, 파는 것은 할 수 없습니다. 권하고 싶을 때는 이 페이지 주소를 알려 주세요. 전체 내용은 [이용 조건](LICENSE)(영어)에 있습니다.
이 저장소에는 안내 문서가 있고, 설치 파일은 [배포 페이지](https://github.com/OneJunyoung/all-in-one-ide/releases)에 있습니다. 질문, 바라는 점, 오류는
[이슈](https://github.com/OneJunyoung/all-in-one-ide/issues)에 남겨 주세요.

## 지금 되는 것

- 탭과 분할 칸에서 터미널과 에이전트 세션을 실행합니다. 창을 닫거나 Host를 다시 시작해도 계속 실행됩니다. 컴퓨터를
  다시 켠 뒤에는 이전 세션 복원을 제안하며, 확인하기 전에는 아무것도 시작하지 않습니다.
- Claude Code, Codex, Grok, OpenCode(DeepSeek 연결 포함), Antigravity CLI 시작 버튼과 폴더 선택 창이 있습니다. 첫 실행
  설정에서 설치와 로그인을 도와줍니다.
- 프로젝트, 세션, 하위 세션을 보여 주는 작업 지도(지도, 목록, 보드)와 모드 표시가 있습니다.
- 에이전트 세션끼리 메시지를 주고받습니다. 횟수 제한이 있고 기록을 볼 수 있습니다.
- 에이전트가 함께 쓰는 도구: MCP 서버 목록 하나, 공용 스킬, 키 보관함, 에이전트별 프로필.
- 세션 프로그램(각 세션이 실행한 프로그램과 메모리), 시스템 모니터, 도구 버전 패널.
- 이 프로그램을 실행하는 다른 PC에서 페어링 후 이 컴퓨터의 터미널을 열 수 있습니다. 탭과 칸 배치, 글자 크기는 컴퓨터마다 따로 유지되고, 터미널 폭은
  지금 사용 중인 컴퓨터에 맞춰집니다.
- Android 휴대폰 앱: 세션과 터미널을 보고, 질문과 권한 요청을 알림으로 받습니다. Tailscale로 연결합니다([앱 받는 방법](docs/guide.ko.md#휴대폰)).
- 안드로이드 기기와 에뮬레이터(목록, 화면, 화면 저장, 녹화, APK 설치)와 선택해서 켜는 에이전트용 도구.
- 에이전트가 사용할 인터넷 회선 선택, 에이전트용 창 없는 브라우저(지켜볼 수 있습니다).
- Windows Sandbox 안에서 에이전트가 따로 쓰는 Windows 데스크톱. 설정에서 허용하기 전에는 꺼져 있으며, Windows Sandbox가 있는 에디션의 Windows 11 24H2 이상이 필요합니다.
- 터미널 옆에서 검색하고 웹 페이지를 읽는 웹 패널(IDE와 분리되어 있습니다)과 창 색 테마 9가지.
- 서명된 배포 버전으로 자동 업데이트(끌 수 있음), 이전 버전으로 되돌리기, 로그인할 때 자동 시작.
- 화면 언어는 한국어, 영어, 일본어, 중국어(간체), 스페인어입니다. 처음에는 Windows 표시 언어를 따르고, 없는 언어면 영어로 시작합니다. 설정(⚙ 설정)의
  "언어 / Language"에서 바꿉니다. 일본어, 중국어, 스페인어는 아직 원어민이 확인하지 않았습니다. 고칠 곳을 알려 주시면 반영합니다.

## 필요한 것

실행할 때:

- Windows 11, x64. 사용자 계정 컨트롤(UAC)이 켜져 있어야 합니다(Windows 기본값).
- Microsoft Edge WebView2 Runtime(최신 Windows 11에 포함).
- PowerShell 7(`pwsh`)을 권장합니다. 새 터미널이 사용하며, 없으면 Windows PowerShell을 씁니다.
- 사용하실 에이전트 CLI와 본인 계정. 함께 제공하지 않으며, 첫 실행 설정이 설치를 도와줍니다. 그중 npm으로 설치하는 것은 컴퓨터에
  [Node.js](https://nodejs.org/)가 있어야 합니다. AIO 자체는 필요한 Node.js를 함께 가지고 옵니다.
- 선택: Tailscale(휴대폰), `adb`와 scrcpy(안드로이드), Chrome 또는 Edge(에이전트 브라우저).

## 휴대폰 연결

**휴대폰 연결** 버튼(설정 > 기기)은 Tailscale을 사용합니다. 컴퓨터와 휴대폰에 Tailscale을 설치하고 같은 계정으로
로그인해 주세요. 이 버튼이 스스로 집 안 네트워크에 컴퓨터를 여는 일은 없습니다. 휴대폰 앱은 Play 스토어가 아니라 위의 파일로 직접 설치합니다.
순서는 [사용 설명서](docs/guide.ko.md#휴대폰)에 있습니다.

## 데이터 위치

| 폴더 | 내용 |
|---|---|
| `%LOCALAPPDATA%\Programs\AllInOneIDE` | 설치된 프로그램 |
| `%LOCALAPPDATA%\Programs\AllInOneIDE Setup` | "설치된 앱"에서 제거할 때 쓰는 파일 |
| `%LOCALAPPDATA%\AllInOneIDE` | 키, 페어링한 기기, 세션, 로그, 가져온 스킬 |
| `%APPDATA%\AllInOneIDE` | 설정, 단축키, 프리셋 |
| `%LOCALAPPDATA%\dev.allinoneide.desktop` | 창이 쓰는 브라우저 프로필(웹 패널의 로그인 정보와 쿠키 포함) |

이 프로그램은 자체 계정이 없고, 이 프로젝트의 서버로 사용 정보를 보내지 않습니다. 다만 에이전트 CLI, 도구 버전 확인, GitHub의 새 버전 확인,
직접 또는 에이전트가 여는 웹 페이지는 인터넷을 사용합니다. 자세한 내용은 [개인정보](PRIVACY.md)에 있습니다.

## 링크

- [사용 설명서](docs/guide.ko.md) · [설치, 업데이트, 제거](docs/setup/install.md) · [AI 에이전트로 설치](docs/setup/install-by-agent.md)
- [보안](SECURITY.md) · [개인정보](PRIVACY.md) · [코드 서명](docs/code-signing.md)
- [이용 조건](LICENSE)(영어) · [외부 라이선스 고지](THIRD_PARTY_NOTICES.md)
