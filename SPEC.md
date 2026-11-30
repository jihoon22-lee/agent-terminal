# Agent Terminal — 구현 명세

이 문서는 첫 릴리스의 요구사항이자 구현 계획이다. [AGENTS.md](AGENTS.md)의 범위 제한을 따른다. 예시 명령과 설정은 구현할 인터페이스이며 이미 구현됐다는 뜻이 아니다.

## 1. 목표와 범위

사용자가 관리 터미널에서 작업하고, 기존 OpenCode가 그 터미널의 실제 화면을 읽어 오류를 분석하거나 키 입력을 통해 작업을 이어간다. 사용자는 언제든 AI의 입력 권한을 회수하고 작업을 계속할 수 있다. 일반적인 파일 검색·편집 및 독립적인 셸 명령은 OpenCode 기본 도구를 사용한다.

- 필수: WSL Ubuntu 24.04/26.04(x86_64), Bash, OpenCode 1.19.x, tmux와 Zellij.
- tmux 검증 기준: 3.4 및 3.6a. Zellij 검증 기준: 0.46.1. 버전 숫자만으로 모든 기능을 보장하지 않으며 실제 CLI 동작을 검사한다.
- 두 백엔드 모두 생성, 연결, 화면 조회, 키 입력, 분리, 재연결, 종료를 지원한다. 한 PC에 둘 다 설치할 필요는 없다. 세션별 백엔드 선택을 지원한다.
- 사용자 영역 설치, 외부 네트워크 없는 Bridge 실행, 기존 셸 초기화 파일과 OpenCode 설정 보존.
- 범위 밖: 기존 일반 PTY에 사후 침투, 자체 터미널 에뮬레이터/채팅 UI/에이전트 하네스, 원격 Bridge, OpenCode 서버 관리, 자동 의존성 설치, 명령 재실행을 통한 세션 복원, 자동 작업 재개, 추가 셸/플랫폼. 첫 릴리스에 끼워 넣지 않는다.

## 2. 사용 흐름과 CLI

| 명령 | 동작 |
|---|---|
| `init` | OS, 셸, 설치 경로, 버전 탐색; 기본 백엔드 선택 및 설정 저장. 자동 설치하지 않는다. |
| `doctor [--deep]` | 일반 진단은 읽기 전용; deep은 격리된 임시 세션에서 실제 동작 검증 후 정리. 모델 호출은 하지 않는다. |
| `start [--backend tmux\|zellij\|auto] [--cwd DIR] [--name NAME] [--shell-only]` | 기본 Bash pane과 OpenCode TUI pane을 생성 후 연결. shell-only는 Bash pane만 생성. |
| `list`, `status [ID]` | 소유 세션, 백엔드, pane, 연결 상태, 제어권 및 오류 표시. |
| `attach SESSION [--read-only]` | 관리 세션에 연결. 읽기 전용이 지원되지 않으면 명확히 거부. |
| `grant TERMINAL`, `revoke TERMINAL` | 사용자가 선택한 작업 pane의 입력 권한 허용/회수. AI 자신은 권한을 부여할 수 없다. |
| `privacy TERMINAL on\|off` | 사용자 요청으로 AI의 화면·입력 접근 차단/해제. 해제 시 새 grant가 필요하다. |
| `mcp` | OpenCode가 실행하는 stdio MCP. 터미널 출력이나 로그를 stdout에 섞지 않는다. |
| `daemon`, `daemon stop` | 내부 로컬 Bridge의 실행/종료. 작업 세션은 유지한다. |
| `stop SESSION` | 소유 세션의 종료. 작업이 끝나지 않았을 수 있으므로 확인 또는 명시적 옵션을 요구한다. |

연결 해제는 각 백엔드의 기본 detach 기능을 사용한다. 단축키는 실제 설치본의 설정에 맞게 안내한다. `start`는 같은 이름의 세션을 자동 덮어쓰지 않는다. 현재 멀티플렉서 내부에서 실행할 경우 중첩을 기본 거부하고 새 일반 터미널에서 실행하도록 안내한다.

**모드 A:** 기존 OpenCode CLI에 MCP만 등록하고 관리 Bash 세션을 별도로 사용한다. OpenCode 실행 경로 탐색은 이 모드에 필수가 아니다.
**모드 B:** `start`로 Bash와 기존 OpenCode TUI를 나란히 실행한다. 이때 OpenCode 경로가 필요하다. OpenCode pane은 AI 제어 대상에서 항상 제외한다. 사용자는 실제 OpenCode TUI에서 질문, 모델 선택, 권한 응답을 그대로 사용한다.

## 3. 구조

```text
Existing terminal client
  └─ tmux or Zellij
       ├─ Bash / work pane       <── observe and input
       └─ OpenCode TUI            ── MCP stdio ──┐
                                                 │
agent-terminal CLI ── Unix socket ── Bridge daemon
                                      ├─ session registry / input grants
                                      ├─ discovery / configuration
                                      ├─ Bash environment adapter
                                      └─ TmuxBackend / ZellijBackend
```

최종 실행 파일은 `agent-terminal` 하나다. daemon과 MCP는 같은 바이너리의 실행 모드다. 기존 OpenCode가 LLM을 호출하며 Bridge가 모델을 직접 호출하지 않는다.

초기에는 Cargo 패키지 하나와 다음 모듈로 충분하다: `cli`, `config`, `discovery`, `daemon`, `session`, `mcp`, `opencode`, `backend/{mod,tmux,zellij}`, `shell/bash`. 프로토콜은 작은 serde 타입으로 구성한다. Tokio, clap, serde, TOML, tracing 및 검증된 MCP SDK를 사용하되 필요한 의존성만 추가한다. Rust stable과 Cargo.lock을 사용한다. 별도 DB, 다수 crate 및 프레임워크 도입은 하지 않는다.

### 실행 및 로컬 IPC

- 사용자당, WSL 배포판별로 daemon 하나를 필요 시 기동한다. 기동 잠금, 소켓 응답 확인, 제한 시간으로 동시 시작을 처리한다. systemd는 필수가 아니다.
- Unix domain socket은 사용자 전용 디렉터리(0700) 안에 만들고 소켓은 0600으로 제한한다. peer UID를 검사한다. 공용 TCP 포트와 웹 서버를 열지 않는다.
- 간단한 길이 제한 JSON 요청/응답(버전, request_id, method, params, result/error). 초기 최대 요청 64 KiB. 메시지 framing, 제한 시간, 요청별 취소 및 동시 요청 수 제한을 구현한다. 관리 CLI 요청과 MCP 도구 요청을 논리적으로 구분한다.
- 동일 UID의 악성 프로그램을 격리하는 보안 샌드박스는 아니다. 도구 인자만으로 소유권을 주장하거나 권한을 높일 수 없도록 한다.
- 세션 기록은 원자적으로 갱신한 소규모 JSON으로 저장한다. backend, server/session/pane 식별자, 소유 표식 및 필요한 경로만 보존하고 입력 권한은 재시작 후 복원하지 않는다. 잠금 파일이나 PID만으로 프로세스 소유를 판단하지 않는다.

## 4. 실행 파일 탐색과 설정

탐색 우선순위: 명령의 명시적 경로 > `AGENT_TERMINAL_{OPENCODE,TMUX,ZELLIJ,BASH}_PATH` > config 지정 경로 > 현재 Linux PATH > 알려진 설치 경로.

- OpenCode 후보: ~/.opencode/bin/opencode, ~/.local/bin/opencode, /usr/local/bin/opencode, /usr/bin/opencode. npm 등 PATH에 있는 실행 가능한 Linux 런처도 허용.
- tmux 후보: /usr/bin/tmux, /usr/local/bin/tmux, ~/.local/bin/tmux.
- Zellij 후보: ~/.cargo/bin/zellij, ~/.local/bin/zellij, /usr/local/bin/zellij, /usr/bin/zellij.
- Bash 후보: 계정 기본 셸, $SHELL, /bin/bash, /usr/bin/bash. 첫 버전은 실제 Bash만 지원.
- 명시적으로 지정한 경로가 잘못된 경우 다른 설치본으로 조용히 대체하지 않는다. 여러 후보는 경로·버전과 우선순위를 보여주고 init에서 선택할 수 있게 한다. PATH에서 빈 항목/상대 경로는 자동 선택하지 않는다. Windows .exe 등 Windows interop 실행본은 제외한다.
- 실행 가능 여부, 심볼릭 링크, 플랫폼/아키텍처, 실제 버전 및 필수 기능을 확인한다. 셸 래퍼는 실행 검증한다. 모든 subprocess는 절대 경로와 argv 배열을 사용한다. 버전 확인에 제한 시간을 둔다. 저장한 경로가 업데이트되거나 사라지면 재검증하고 사용자에게 알린다.
- `auto`는 시작 전에 호환되는 기본 tmux, 그다음 Zellij를 선택한다. 명시 백엔드가 불가능하면 실패한다. 생성이 시작된 뒤 자동 전환하거나 실행 중 세션을 마이그레이션하지 않는다.

XDG_CONFIG_HOME(기본 ~/.config)/agent-terminal/config.toml, XDG_STATE_HOME(기본 ~/.local/state)/agent-terminal에 최소 상태 및 로그를 둔다. 실행 파일 기본 설치 위치는 ~/.local/bin. XDG_RUNTIME_DIR을 우선 사용하되 없거나 안전하지 않으면 사용자 전용 0700 런타임 디렉터리를 Linux 파일시스템에 생성하고 소유권, symlink 및 소켓 경로 길이를 확인한다. /mnt/c 등의 Windows 파일시스템에 런타임 소켓을 두지 않는다.

```toml
default_backend = "tmux"
[executables]
opencode = "auto"
tmux = "auto"
zellij = "auto"
bash = "auto"
[shell]
startup_mode = "interactive"
[terminal]
scrollback_lines = 10000
[security]
record_output = false
```

경로 값은 auto 또는 절대 경로이며, 사용자 입력의 선두 ~/만 명시적으로 확장할 수 있다. 알 수 없는 값은 친절한 오류를 반환한다. config 갱신은 원자적으로 처리하고 파일 권한을 제한한다.

## 5. 백엔드 및 세션 관리

공통 인터페이스는 capability 확인, 세션 생성/목록/연결/종료, pane 생성/조회, 화면 및 스크롤백 조회, 텍스트/키 입력을 제공한다. 구체적인 명령, 출력 파싱, 종료 코드는 백엔드 모듈 내부에 둔다. 실제 명령을 검증한 뒤 작성하며 범용 추상화 자체를 별도 개발 목표로 만들지 않는다.

| 기능 | tmux | Zellij |
|---|---|---|
| 격리 | 별도 -S 소켓 및 -f 설정 | 전용 소켓 디렉터리/설정/세션 이름으로 격리 가능 여부 검증 |
| 시작 및 연결 | new-session / attach-session | attach의 생성 옵션, layout 및 attach |
| pane 식별 | list-panes의 고유 pane ID | action list-panes의 JSON 및 terminal pane ID |
| 화면/이전 출력 | capture-pane | action dump-screen |
| 문자·키 입력 | send-keys의 literal/key 모드, 필요시 안전한 paste | action write-chars/paste/send-keys |
| 변화 관찰 | 우선 bounded snapshot polling | 우선 bounded snapshot polling |
| 종료 | 소유 세션 대상 kill-session | 소유 세션을 지정해 종료 |

tmux Control Mode 및 Zellij subscribe/events는 출력 의미와 지원 버전이 서로 다르다. 초기에는 두 백엔드가 공통으로 제공하는 화면 스냅샷 기반 wait를 구현한다. 실시간 스트리밍이 필요해질 때 해당 인터페이스를 추가한다. 공식 참고: [tmux Control Mode](https://github.com/tmux/tmux/wiki/Control-Mode), [Zellij CLI actions](https://zellij.dev/documentation/cli-actions), [Zellij scripting](https://zellij.dev/documentation/cli-recipes.html). 설치본의 --help와 실행 검증이 우선이다.

기존 멀티플렉서의 일반 세션은 읽거나 수정하거나 종료하지 않는다. Zellij의 웹 서버/원격 플러그인 및 디스크 세션 직렬화·명령 복원은 관리 설정에서 끈다. 실제로 설정이 적용되는지 검사한다. 지원하지 않는 기능은 capability=false로 표시하고 필수 격리가 불가능하면 시작을 거부한다.

관리 세션마다 UUID, backend, backend instance, backend session ID, pane ID, pane 역할(work/agent), 세대 번호를 매핑한다. 이름이나 포커스가 같은 pane으로 바뀌어도 기존 ID가 새 대상에 연결되지 않게 한다. 모든 읽기/입력/종료 전에 대상 생존 및 등록 상태를 확인한다. 타임아웃 이후 실행 여부가 불명확하면 상태를 다시 읽고 자동 재전송하지 않는다.

사용자가 창을 닫거나 MCP/daemon이 종료되어도 백엔드가 살아 있는 동안 작업은 유지한다. 재연결 시 소유 표식·서버 정체성·세션과 pane을 확인하고, 확인할 수 없는 대상은 조작하지 않는다. WSL 종료 또는 재부팅으로 실제 프로세스가 사라지면 종료로 표시하며 명령을 복원하거나 다시 실행하지 않는다.

## 6. Bash 환경

- 사용자용 pane은 기본적으로 Bash interactive mode(-i)로 시작한다. 로그인 셸이 필요한 경우에만 설정으로 -l을 지원한다. Bash의 정상 시작 규칙을 이용하여 ~/.bashrc, 로그인 초기화 파일을 보존한다. 파일을 자동 수정하거나 --norc를 기본으로 사용하지 않는다.
- 현재 작업 경로, HOME, PATH, locale, 프록시, SSH_AUTH_SOCK, DISPLAY/WAYLAND_DISPLAY 등 실제 작업에 필요한 환경을 새 세션에 상속한다. 상주 서버의 오래된 환경에 의존하지 않도록 새 세션의 환경 갱신을 검증한다. TERM, 터미널 크기 및 terminfo는 백엔드에 맞춘다. 전체 환경변수 값은 수집/로그/모델 반환하지 않는다.
- 별도의 새 셸은 기존 셸의 수동 export, cd, alias, 함수와 작업 상태를 완전히 복제할 수 없다. 같은 관리 pane을 공유하는 경우에만 해당 상태를 유지한다.
- Shell adapter는 Bash 시작/환경 처리 및 확인 가능한 로컬 셸 상태를 담당한다. 프롬프트 문자열만으로 입력 대기 상태나 종료 코드를 단정하지 않는다. SSH 또는 중첩 셸에서 현재 셸/CWD/호스트를 확인할 수 없으면 unknown으로 반환한다.
- 첫 릴리스에서는 화면 확인 후 literal 텍스트와 키 입력으로 명령을 수행할 수 있으면 된다. 정확한 프롬프트/종료 코드 연동 및 terminal_run은 후속 기능이다. 향후 훅을 도입할 경우 사용자 rc를 수정하지 않고 기존 PROMPT_COMMAND와 종료 코드 의미를 보존한다.

## 7. OpenCode v1 및 MCP

`opencode --version`에서 1.19.x를 확인하고 실제 설치본의 MCP 연결을 검증한다. 최신 v2 설정 구조를 사용하지 않는다. 기본 MCP 등록 형태(경로는 설치 위치로 치환):

```json
{
  "mcp": {
    "agent_terminal": {
      "type": "local",
      "command": ["/home/user/.local/bin/agent-terminal", "mcp"],
      "enabled": true
    }
  }
}
```

기존 CLI 사용 시 명시적으로 등록하도록 안내하고 기존 설정은 유지한다. 자동 등록을 지원한다면 사용자 동의, 백업, JSON/JSONC 안전한 부분 병합과 충돌 검사를 필수로 한다. 통합 모드는 프로세스 한정 설정 overlay(실제 v1의 OPENCODE_CONFIG_CONTENT 동작 검증)로 MCP를 등록한다. 다른 provider, 모델, 인증, MCP, 플러그인 설정을 유지한다. 실패하면 실행하지 말고 이유를 보여준다. 전역 설정을 덮어쓰지 않는다.

MCP 초기화, tools/list, tools/call, 오류, timeout 및 취소를 지원한다. stdout은 프로토콜 전용이다. 연결 재시도는 읽기와 handshake에만 안전하게 적용한다. OpenCode v1에서 MCP 프로세스가 여러 대화에 공유될 수 있고 기본 호출에서 신뢰할 수 있는 대화 ID가 없을 수 있으므로, 처음에는 명시적으로 등록된 **에이전트 인스턴스/워크스페이스 단위**로 접근 범위를 제한한다. 통합 모드는 세션별 일회성 연결 자격을 전달한다(로그·모델 인자에 노출하지 않음). 별도 CLI 모드는 사용자 승인된 연결에 작업 pane을 지정한다. 동일 인스턴스 내 대화별 완전 격리를 주장하지 않으며 제어 중에는 하나의 대화만 사용하도록 안내한다. 정확한 대화별 바인딩이 실제로 필요할 때만 v1 플러그인 연동을 추가한다.

| MCP tool | 입력/동작 |
|---|---|
| terminal_list | 허용된 작업 pane 목록 및 capabilities |
| terminal_status | terminal_id; 확인된 연결/상태/제어권 |
| terminal_snapshot | terminal_id; 화면 텍스트, 크기, 가능한 커서 위치, snapshot_id |
| terminal_scrollback | terminal_id, limit, cursor; 최대 200줄 페이지 |
| terminal_type | terminal_id, snapshot_id, text; literal 입력, Enter 자동 전송 없음 |
| terminal_press | terminal_id, snapshot_id, keys; 허용된 특수키/Enter 입력 |
| terminal_wait | terminal_id, snapshot_id, timeout_ms; 화면 변화 또는 지정한 literal 출력 대기 |
| terminal_interrupt | terminal_id, snapshot_id; 명시적 Ctrl+C 입력(프로세스 종료 보장 아님) |
| terminal_release | terminal_id; 자신의 입력 권한 반환 |

초기에는 세션 생성/종료 및 권한 부여를 사용자 CLI에서만 수행한다. 파일 읽기/수정, 일반 bash 실행 도구는 중복 구현하지 않는다. tool 설명에는 현재 셸과 작업 환경을 유지할 때, 사용자 화면을 읽거나 TUI를 조작할 때 우선 사용하라는 지침을 넣는다. 스냅샷 ID에는 대상 세대와 화면 revision을 결합하고 입력 직전 상태를 다시 검증한다. 오래된 화면·대상 변경은 STALE_SNAPSHOT으로 반환한다. grant와 snapshot 확인은 입력과 원자적인 외부 보안 경계가 아니므로 경합 가능성은 사용자에게 안내한다.

## 8. 제어권과 데이터 보호

기본 접근은 허용된 pane의 관찰만 가능하다. 사용자 grant 이후에만 해당 연결의 해당 pane에 입력한다. 사용자 CLI에서 언제든 revoke 가능하고, MCP 연결 종료·daemon 재시작·대상 교체·privacy 활성화 시 권한을 철회한다. 권한 변경과 도구 요청은 pane별로 직렬화한다. 취소된 대기 작업은 입력하지 않으며 이미 전달된 키는 되돌릴 수 없다.

기존 tmux/Zellij 클라이언트에서의 직접 키 입력은 Bridge mutex만으로 막을 수 없다. 첫 릴리스의 일반 통합 모드는 **협조적 제어권 전환**으로 명시한다. grant 때 사용자에게 작업 pane의 입력을 중단하도록 알리고, 별도 CLI에서 즉시 revoke할 수 있게 한다. 백엔드의 읽기 전용 연결을 검증한 경우 읽기 전용 관찰도 지원한다. 모든 입력 중재가 검증되지 않았다면 강제 독점 제어를 제공한다고 표시하지 않는다. OpenCode TUI와 사용자 작업 pane을 함께 사용하는 중에도 AI pane으로 입력할 수 없다.

privacy는 해당 pane의 모든 AI 조회·대기·입력 및 캐시 접근을 차단한다. SSH 인증, 토큰 입력 등은 사용자만 수행한다. 해제 뒤 비공개 기간의 과거 출력이 다시 노출되지 않도록 기존 스크롤백 접근을 제한한다. 구분이 불가능하면 사용자의 명시적 초기화/새 pane이 필요하며 자동으로 기록을 지우지 않는다. 이미 모델에 전달된 정보를 회수할 수는 없다. 터미널 출력은 모델 제공자에게 전송될 수 있으므로 사용자에게 안내한다.

출력은 기본 현재 화면, 이전 출력 최대 200줄, 도구 응답 32 KiB 이하. 잘림 및 다음 페이지를 표시하고 UTF-8 문자를 중간 절단하지 않는다. ANSI/OSC 제어 문자는 정제하고 실행 가능한 지시로 해석하지 않는다. wait는 기본 250~500ms 간격의 제한된 조회, 기본 10초/최대 30초로 시작한다. 변화가 없으면 timeout이며 작업 성공/종료로 해석하지 않는다. raw 출력과 명령 내용은 디스크 로그에 기본 기록하지 않는다. 오류에는 구조화된 코드(NOT_FOUND, UNSUPPORTED, PERMISSION_DENIED, PRIVATE, STALE_SNAPSHOT, TIMEOUT, UNCERTAIN 등)와 민감정보를 제거한 설명을 제공한다.

## 9. 설치와 진단

Ubuntu 24.04 기반에서 x86_64 Linux 실행 파일을 빌드하고 26.04에서도 확인한다. 기존 tmux/Zellij/OpenCode를 사용한다. 누락 시 설치 방법을 안내하며 root 권한을 요청하거나 자동 다운로드하지 않는다. 필요한 백엔드가 하나만 있어도 사용 가능해야 한다.

첫 배포는 단일 바이너리, 간단한 사용자 영역 설치/제거 스크립트, 체크섬을 제공하는 압축 파일이면 충분하다. 제거는 제품이 설치한 파일만 대상으로 하고, 살아 있는 관리 세션이 있다면 먼저 알린다. 사용자 설정은 기본 보존한다. 업데이트는 사용자가 명시적으로 수행한다. 번들 의존성 및 자동 업데이트는 후속으로 미룬다.

doctor는 OS/WSL/아키텍처, Bash, 실행 경로/버전/필수 옵션, 소켓 권한, UTF-8 및 terminfo, 설정과 MCP 연결을 점검한다. 일반 doctor는 실제 작업이나 모델 호출을 하지 않는다. deep 검사는 별도 임시 소켓/세션으로 생성·읽기·입력·종료를 실측한다. 합성 연결 성공과 실제 모델 호출 성공을 구분한다.

## 10. 구현 순서 및 첫 릴리스 완료 기준

| 단계 | 구현할 것 | 다음 단계로 넘어가는 조건 |
|---|---|---|
| 1 | Cargo 프로젝트, 실행 경로 탐색, config, init/doctor | 두 Ubuntu 대상에서 설치본 진단. 누락·잘못된 경로 처리. |
| 2 | tmux adapter, Bash pane, start/attach/list/stop, snapshot 및 입력 | 실제 Bash의 alias·환경·cwd가 같은 pane에서 유지되고 detach 후 재연결. |
| 3 | daemon/IPC, 세션 등록, MCP, grant/revoke/privacy, wait | 실제 OpenCode 1.19.x에서 작업 pane 관찰·키 입력. 권한·대상 오류가 거부됨. |
| 4 | Zellij adapter | 2~3단계와 동일한 필수 기능 및 테스트를 통과. |
| 5 | 통합 레이아웃, 사용자 설치/제거, 재연결 검증 | 두 백엔드의 Bash + OpenCode TUI와 기존 CLI 연동을 각각 사용 가능. |

각 단계는 실행 가능한 작은 결과를 먼저 만들고 테스트한다. 정확한 계약 확인을 위한 최소 실험은 허용하지만 대규모 설계 산출물을 만들지 않는다.

필수 수용 테스트:

- 두 WSL Ubuntu(24.04, 26.04)에서 두 백엔드를 각각 확인한다. 버전, 실제 OpenCode 패치 버전을 기록한다. 해당 환경에 접근할 수 없으면 자동 Linux 테스트와 실제 WSL 검증을 구분하여 미검증으로 표시한다.
- 기존 .bashrc의 alias, 수동 export, cd 및 대화형 Bash 설정이 같은 pane에 남는다. 일반 셸, REPL, 인증이 끝난 테스트용 SSH, 긴 실행 작업, 한글/UTF-8, ANSI 및 창 크기 변경을 확인한다.
- OpenCode TUI로 현재 테스트 오류를 읽고, 허용 후 작업 pane에서 문자열/키를 입력하고, 사용자가 제어권을 돌려받는다. 실제 LLM이 없는 MCP 합성 테스트와 실제 모델 1회 이상 수행 검증을 분리한다. 모델 검증은 사용자 승인 및 기존 모델 연결이 있을 때만 실행한다.
- 여러 세션에서 다른 pane ID, AI pane, stale snapshot, grant 없는 입력, revoke 후 입력, privacy 중 읽기/입력, 취소 및 잘못된 ID가 거부된다. 협조적 입력 제한을 강제 독점이라고 오인시키지 않는다.
- 창 닫기/detach, MCP 종료, daemon 재기동 후 소유 세션 재발견; WSL 종료 뒤 재실행 금지. 타임아웃 후 키/명령이 자동 반복되지 않는다. 일반 사용자 세션과 설정은 영향을 받지 않는다.
- 외부 네트워크 차단 상태에서 Bridge, 설치된 백엔드 및 합성 MCP가 동작한다. 로그에 터미널 본문, 환경변수 값, 토큰이 남지 않는다.
- cargo fmt --check, cargo clippy, cargo test를 통과한다. CI에서는 가능한 Linux 테스트를 실행하고, 실제 WSL 및 모델 테스트가 필요한 부분은 구분한다. 테스트는 임시 사용자 설정/소켓/세션을 사용하고 다른 작업을 종료하지 않는다.

필수 기능이 실제 환경에서 검증되면 첫 릴리스로 종료한다. 실제 접근 불가 환경은 미검증으로 명시한 시험판까지만 배포한다. 미완료 항목을 성공으로 표시하지 않는다. 후속 후보는 고급 shell hook/terminal_run, 실시간 스트리밍, 외부 세션 명시적 가져오기, 더 강한 입력 중재와 추가 프런트엔드 연동 정도로 제한한다. 첫 릴리스의 필수 범위에 추가하지 않는다.
