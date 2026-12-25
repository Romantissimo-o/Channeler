# Channeler

프로젝트를 고르고 채널(AI 계정)을 고르면 Claude Code나 Codex를 바로 열어 주는 Windows용 무료 앱입니다. 작업 환경은 그대로 두고 AI 계정만 바꿉니다.

- **프로젝트별로 엽니다.** 자주 쓰는 폴더를 등록해 두고, 고른 채널로 앱 안에서 엽니다. 원하면 외부 터미널로도 열 수 있습니다. 프로젝트마다 지난 대화를 보여 주고 마지막에 쓴 채널을 기억합니다.
- **대화 화면으로 봅니다.** Claude Code와 Codex의 대화를 읽기 쉽게 보여 주고, 언제든 터미널 화면으로 바꿀 수 있습니다. 그림과 파일도 붙여넣을 수 있습니다.
- **계정을 여러 개 씁니다.** 계정을 추가할 때 "똑같은 환경"을 켜면 설정, MCP, 플러그인, 스킬, 대화 기록을 기본 채널과 같이 쓰고 로그인과 사용량만 따로 갑니다.
- **남은 한도를 봅니다.** 채널마다 5시간·주간 사용량과 초기화 시각을 보여 줍니다. 확인할 때 AI 요청은 나가지 않습니다.
- **다른 AI로 이어갑니다.** Claude Code에서 하던 대화를 Codex에서, 또는 그 반대로 이어서 엽니다. 최근 대화를 메모로 만들어 새 AI가 먼저 읽게 합니다.
- **10개 언어를 지원합니다.** 처음에는 Windows 표시 언어를 따르고, 톱니바퀴에서 바꿀 수 있습니다.
- **로그인 정보를 다루지 않습니다.** 로그인은 공식 CLI 화면에서 하고, 앱은 비밀번호나 토큰을 읽거나 저장하지 않습니다.

## 설치

1. [최신 릴리스](https://github.com/Romantissimo-o/Channeler/releases/latest)에서 `Channeler_<버전>_x64-setup.exe`를 받아 실행합니다.
2. 처음 실행하면 Windows SmartScreen이 "Windows의 PC 보호" 창을 띄울 수 있습니다. 코드 서명 인증서가 없는 무료 배포판이라서 나오는 경고입니다. **추가 정보 → 실행**을 누르십시오.
3. 설치는 내 사용자 계정에만 되며(관리자 권한 필요 없음), 시작 메뉴에 Channeler가 생깁니다.

**업데이트**: 새 버전이 나오면 앱 위쪽에 업데이트 버튼이 뜹니다. 누르면 받아서 설치하고 다시 켜집니다. 업데이트 파일은 서명돼 있어서 앱은 서명이 맞는 파일만 설치합니다.

**제거**: Windows 설정 → 앱 → 설치된 앱 → Channeler → 제거. CLI의 로그인과 대화 기록은 지워지지 않습니다.

### 요구 사항

- Windows 10 또는 11 (64비트)
- [Claude Code](https://code.claude.com/docs) 또는 [Codex CLI](https://github.com/openai/codex)와 각자의 계정
- Microsoft Edge WebView2 런타임. Windows 11에는 기본으로 들어 있고, 없으면 설치 파일이 받아서 설치합니다.

## 다른 AI로 대화를 넘길 때

**마지막 대화 이어서**로 열 때 가장 최근 대화가 다른 AI에 있으면 그 대화를 넘깁니다. 처음 한 번 물어보고, 나중에 끌 수 있습니다.

- 내가 한 말, AI의 답, 고친 파일 이름의 일부가 새로 여는 AI의 회사(Anthropic 또는 OpenAI)로 전달됩니다.
- 명령 출력과 파일 내용은 따로 넣지 않고, 흔한 형식의 API 키는 가립니다. 대화에 직접 붙여 넣은 글은 넘어갈 수 있습니다.
- 메모는 내 PC에서 만들며 Romantissimo로는 아무것도 보내지 않습니다.

## 버그 신고·건의

[Issues](https://github.com/Romantissimo-o/Channeler/issues)에 남겨 주십시오. 버전(설치된 앱 목록), Windows 버전, 쓰는 AI와 CLI 버전, 재현 순서를 적어 주시면 도움이 됩니다.
무료로 배포하는 소프트웨어라 답변이나 수정 시점은 보장하지 않습니다.

## 라이선스

Channeler는 Romantissimo Inc.가 만든 **무료 소프트웨어(프리웨어)** 입니다. 소스 코드는 공개하지 않습니다.
개인 용도와 상업 용도 모두 무료로 쓸 수 있습니다. 판매와 다른 곳에 올려 재배포하는 것은 허락하지 않습니다. 자세한 내용은 [EULA.txt](EULA.txt)를 보십시오.

들어 있는 오픈소스 구성 요소와 그 라이선스는 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다.

Claude와 Claude Code는 Anthropic의, Codex는 OpenAI의 상표입니다. Channeler는 두 회사와 제휴 관계가 없습니다.

---

## English

Channeler is a free Windows app for Claude Code and Codex. Pick a project, pick a channel (an AI account), and it opens the CLI inside the app, as a chat or as a terminal. You can paste images and files, reopen past conversations, or use an external terminal instead. Accounts can share one environment (settings, MCP servers, plugins, skills, history) while sign-ins and usage stay separate. It shows each account's remaining limits and can hand your latest conversation over from one AI to the other.

- **Install:** download `Channeler_<version>_x64-setup.exe` from the [latest release](https://github.com/Romantissimo-o/Channeler/releases/latest) and run it. If SmartScreen warns about an unknown publisher (the build is not code-signed), click **More info → Run anyway**.
- **Updates:** the app shows an update button when a release is out; updates are signature-checked.
- **Requirements:** Windows 10/11 x64, WebView2 runtime, and Claude Code or Codex CLI with your own account.
- **Privacy:** you sign in through the official CLIs; the app never reads or stores passwords or tokens. Handing a conversation over sends part of it to the provider of the AI you open. The app asks the first time.
- **License:** proprietary freeware by Romantissimo Inc., free for personal and commercial use; see [EULA.txt](EULA.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). The UI follows the Windows display language (Korean, English, Japanese, Simplified and Traditional Chinese, Spanish, Brazilian Portuguese, German, French or Russian) and can be changed with the gear button.
- **Issues:** [GitHub Issues](https://github.com/Romantissimo-o/Channeler/issues).

Claude and Claude Code are trademarks of Anthropic; Codex is a trademark of OpenAI. Channeler is not affiliated with either company.
