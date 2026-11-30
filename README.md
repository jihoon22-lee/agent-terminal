# Agent Terminal

OpenCode가 사용자의 실제 터미널을 관찰하고 조작할 수 있도록 연결하는 Linux용 경량 도구입니다. 기존 터미널, Bash, tmux/Zellij, OpenCode CLI를 대체하지 않습니다.

> 현재 상태: 초기 개발 명세. 아직 설치 가능한 구현이나 릴리스는 없습니다. 아래 명령은 구현 목표입니다.

## 무엇을 해결하는가?

OpenCode의 일반 bash 도구는 파일 작업과 독립적인 명령 실행에 적합합니다. Agent Terminal은 사용자가 작업하던 **같은** 셸과 대화형 프로그램을 AI에게 연결합니다.

- 사용자가 실행한 빌드·테스트의 오류를 현재 터미널에서 읽고 이어서 작업
- alias, 현재 디렉터리, 수동으로 설정한 환경변수를 유지한 채 협업
- REPL, 디버거, 대화형 CLI 및 인증이 끝난 SSH 세션 조작
- 오래 실행되는 작업을 관찰하고 사용자와 AI 사이의 입력 제어권 전환
- 여러 작업 세션과 연결 해제·재접속 지원

일반적인 코드 편집과 명령 실행에는 기존 OpenCode 도구를 우선 사용합니다.

## 최초 지원 범위

| 항목 | 지원 목표 |
|---|---|
| OS | WSL의 Ubuntu 24.04 / 26.04, Linux x86_64 |
| Shell | Bash, 기존 사용자 초기화 파일 유지 |
| 에이전트 | 설치되어 있는 OpenCode 1.19.x |
| 터미널 백엔드 | tmux 3.4 이상 / Zellij 0.46.1 기준 검증 |
| 배포 | 단일 Rust 실행 파일, 일반 사용자 영역 설치 |
| 연결 | MCP stdio + 로컬 Unix domain socket |

두 백엔드는 선택 가능하며 동시에 설치할 필요는 없습니다. 정확한 버전 및 기능 지원은 doctor로 확인합니다. Bridge의 실행 자체에는 외부 네트워크가 필요하지 않습니다. OpenCode의 모델 호출은 기존 설정과 연결에 따릅니다.

## 목표 사용 흐름

```sh
agent-terminal init
agent-terminal doctor
agent-terminal start --backend tmux
# 또는 agent-terminal start --backend zellij
agent-terminal list
agent-terminal attach <session-id>
agent-terminal grant <terminal-id>
agent-terminal revoke <terminal-id>
agent-terminal stop <session-id>
```

기본 작업 환경은 사용자 Bash pane과 기존 OpenCode TUI pane을 나란히 제공하는 형태입니다. AI pane 자체는 제어 대상으로 노출하지 않습니다. 기존 OpenCode CLI에 MCP만 연결하여 관리 터미널을 사용할 수도 있습니다.

기본 백엔드는 tmux입니다. Zellij도 첫 릴리스의 정식 지원 대상입니다. 실행 파일은 자동 탐색하되 원하는 경로를 직접 지정할 수 있습니다. 설정이나 설치본을 동의 없이 변경하지 않습니다.

## 개발 문서

- [AGENTS.md](AGENTS.md): 개발 에이전트의 작업 규칙 및 범위 제한
- [SPEC.md](SPEC.md): 구현 명세, 안전 조건, 작업 순서와 완료 기준

첫 목표는 두 백엔드에서 실제로 동작하는 작은 제품을 완성하는 것입니다. 별도 채팅 UI, 에이전트 하네스, 터미널 에뮬레이터, 원격 관리 서버는 개발 범위가 아닙니다.
