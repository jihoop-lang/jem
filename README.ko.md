# Jem

[English](README.md) · [확장 예제](examples/init.jhps) · [테스트 계획](build.jbuild)

Jem은 Jihoop으로 만든 리눅스용 단일 버퍼 편집기입니다. gui가 Wayland,
X11, Vulkan, 클립보드와 한글 입력기를 담당합니다. 실행 중에 Jihoop
Script로 명령을 바꿀 수 있습니다. 별도 네이티브 스레드가 동시에 언어
서버의 알림을 읽습니다.

![Jem에서 실행 중인 확장 예제](examples/jem.png)

## 실행

형제 프로젝트가 빌드된 Jihoop Project 루트에서 실행합니다.

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
jbuild -C jem build
jem/out/jem jem/examples/init.jhps
```

Jihoop 0.14.0, Jihoop Script 0.1.0, 리눅스 x86-64 또는 AArch64, glibc
2.34 이상, libxkbcommon, Vulkan 1.1과 Wayland 또는 X11 세션이 필요합니다.
첫 빌드는 잠금 파일의 gui와 tui를 가져옵니다. 로컬 저장소를 쓰려면
Jem 디렉터리에서 `jihoop fetch --local gui ../gui --local tui ../tui`를
먼저 실행하세요. `JIHOOP_SCRIPT`로 Script 실행 파일을 지정할 수 있습니다.
개발 빌드는 jbuild가 선택한 VM을 바이너리 옆에 연결합니다. 연결이 없으면
PATH를 사용합니다. Script v0.1.0 릴리스의 `read_fd`와 `@std/io.jhps`가
필요합니다. `JEM_FONT`로
고정폭 TrueType 글꼴을 지정할 수 있습니다. gui에 나눔고딕이 포함됩니다.

예제를 열고 **Ctrl+A**와 **Ctrl+Enter**를 차례로 누르세요. J가 민트색으로
바뀌면 단어를 선택하고 **Ctrl+B**를 눌러 대괄호로 감싸세요. **Ctrl+Z**로
되돌릴 수 있습니다. 파일명 없이 실행하면 빈 버퍼가 열립니다.
`jem/out/jem --safe-mode FILE`은 모든 스크립트를 비활성화합니다.

## 편집

| 키 | 동작 |
| --- | --- |
| Ctrl+O, Ctrl+S, Ctrl+Shift+S | 파일 열기 또는 만들기, 저장, 새 경로에 저장 |
| Ctrl+Q | 종료. 저장하지 않은 변경을 버리려면 한 번 더 누르기 |
| Alt+X, Ctrl+P 또는 Commands 클릭 | 이름 앞부분으로 명령 찾기. 방향키, Tab, Enter 사용 |
| Ctrl+F | 다음 일치 항목 찾기. 끝에서 처음으로 한 번 순환 |
| 방향키, Home, End, Page Up/Down | 이동. Shift로 선택. Ctrl+Home/End는 문서 처음과 끝으로 이동 |
| Ctrl+A, Ctrl+C/X/V | 전체 선택, 복사, 잘라내기, 붙여넣기 |
| Ctrl+Z, Ctrl+Shift+Z 또는 Ctrl+Y | 실행 취소, 다시 실행 |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | 선택 영역 또는 현재 줄 복제, 대문자 변환, 주석 처리 |
| Ctrl+Enter, F5 | 선택 영역 또는 현재 줄 실행, 설정 다시 읽기 |
| Ctrl+G, Escape | 실행 중인 스크립트 중단, 입력창 닫기 또는 선택 해제 |

마우스 드래그로 선택하고 휠로 스크롤할 수 있습니다. 한글 조합 중인
글자는 실행 취소 기록에 남지 않습니다. 한글, 결합 문자, 이어진 이모지의
경계는 tui를 따릅니다. 글꼴과 복잡한 문자 조판은 gui의 지원 범위를
따릅니다. 기본 구문 강조는 Jihoop(`.jhp`)과 Jihoop Script(`.jhps`)에만
적용합니다. 다른 파일은 일반 텍스트로 엽니다.

NUL이 없는 8 MiB 이하의 일반 UTF-8 파일을 열며 새 줄에는 LF를 넣습니다.
파일 열기와 저장은 동기식입니다. 저장 전 디스크와 원본을 비교한 뒤
같은 디렉터리의 임시 파일로 교체합니다. 기존 파일은 사용자가 소유하고
쓸 수 있으며 하드 링크가 하나여야 합니다. 심볼릭 링크는 거부합니다.
새 경로에는 기존 파일을 덮어쓰지 않습니다. 비교 이후 쓰는 도중에 발생한
외부 변경까지 막지는 못합니다. ACL과 확장 속성은 복사하지 않습니다.
실행 취소 기록은 변경 32,768건 또는 변경 데이터 16 MiB를 넘으면 새로 쌓습니다.

## 명령 만들기

`$XDG_CONFIG_HOME/jem/init.jhps`에 신뢰하는 코드를 저장하고 F5를 누르세요.
기본 경로는 `~/.config/jem/init.jhps`입니다. 설정과 직접 실행한 코드는
사용자 권한으로 동작합니다. 프로젝트 디렉터리의 설정은 자동으로 읽지 않습니다.

```jhps
command("shout", text => invoke("uppercase", text) + "!")
command("line-number", text => insert(str(context.line)))
command("location", text => message(context.path))
bind("C-b", "shout")
```

콜백은 선택 영역 또는 줄바꿈을 제외한 현재 줄을 받습니다. 문자열을 반환하면
그 범위를 교체합니다. `insert(text)`는 커서에 삽입하거나 선택 영역을 교체하고,
`message(text)`는 안내를 표시합니다. `context`에 경로, 1부터 시작하는 커서 줄 번호,
선택 여부가 들어 있습니다. `invoke(name, text)`로 Script 명령을 조합할 수 있습니다.
기본 명령과 Script 명령 모두 C-문자, C-S-문자, M-문자에 연결할 수 있습니다.
문자는 영문 소문자를 사용합니다. M-x, C-p, C-g는 예약된 키입니다.
[기본 명령](extensions/defaults.jhps)을 참고하세요.

다시 불러올 때마다 새 VM이 API, 기본 명령, 사용자 설정과 이번에 실행할 영역을
읽습니다. 성공하면 이전 임시 정의와 상태를 교체하고 실패하면 기존 키맵을
유지합니다. F5는 임시 정의를 제거합니다. J는 실행 중 금색, 준비되면 민트색,
VM이 없으면 회색입니다. 한 번에 명령 하나를 처리합니다. 키 연결을 포함해
128개까지 등록할 수 있고 명령 이름은 공백 없는 출력 가능 ASCII 80바이트까지입니다.
설정 파일, 입력, 응답은 각각 64 KiB까지입니다. 3초 초과 또는 취소로 VM이
중단되면 F5로 복구하세요.

## 응답성과 LSP 입력

```sh
jem/out/jem --lsp-stream capture.bin app.jhp
jem/out/jem --lsp-stream - app.jhp < capture.bin
```

서버에서 클라이언트로 보내는 JSON-RPC 프레임을 입력합니다. 헤더는 CRLF,
Content-Length는 UTF-8 바이트 단위입니다. 하단에 메시지 수와 전체 URI 중
마지막 textDocument/publishDiagnostics 목록의 크기가 표시됩니다.
현재는 수신 스트림을 관찰하는 기능입니다. 언어 서버 실행, 문서 변경 전송, 자동 완성,
파일별 진단 연결은 지원하지 않습니다. 잘못된 JSON은 집계하고, 프레임 오류나
4 KiB 초과 헤더, 8 MiB 초과 본문은 읽기를 중단합니다. 중첩 깊이는 64까지이며
메서드와 필드 이름은 이스케이프 없이 작성된 경우를 인식합니다.

- UI 스레드가 gui 창, 갭 버퍼, 커서와 실행 취소 기록을 소유합니다.
- 네이티브 읽기 스레드가 프레임과 JSON을 처리합니다. UI는 원자적으로 공개된
  집계를 초당 최대 10번 읽습니다. 알림마다 UI 작업을 쌓지 않습니다.
- 별도 네이티브 스레드가 파이프로 상주 Script 프로세스와 통신합니다. 소스는
  익명 파일을 표준 입력으로 전달합니다. 명령은 크기가 제한된 사본을 받습니다.
  문서 버전, 커서 또는 선택이 달라지면 늦게 도착한 편집을 버립니다. 구문 오류로
  Script 컴파일러가 종료되거나 명령이 느려져도 편집과 입력을 계속할 수 있습니다.

## 검증

이 디렉터리에서 `jbuild test --list`로 목록을 보고 `jbuild test --show workers/large`로
개별 검사를 확인하세요. `jbuild test editor/search extensions/live`는 편집과 설정 변경을,
`jbuild test workers/flood workers/large`는 25,001개 알림과 진단 5만 개가 담긴
단일 응답을 검사합니다. `jbuild test display/highlight display/edit display/scratch display/live stress/responsive`는
형제 jway 저장소, Script와 Vulkan이 필요합니다. 비공개 Wayland 화면에서
확장 명령이 대기하고 알림이 들어오는 동안 저장한 바이트와 커서 위치를 확인합니다.
