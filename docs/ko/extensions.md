# Jihoop으로 Jem 확장하기

## 명령 설정

Jem 0.12.0은 0.4.0에서 도입한 타입이 있는 콜백을 그대로 사용합니다.
0.4.0보다 오래된 버전에서 명령을 옮길 때는
`fn(*Context) -> Reply` 타입의 함수로 작성한 뒤 `command(jem, name, callback)`으로
등록하세요. 확장 실행에는 Jihoop main을 사용하세요.

`$XDG_CONFIG_HOME/jem/init.jhp`에 신뢰하는 Jihoop 코드를 저장하고 **F5**를
누르세요. 기본 경로는 `~/.config/jem/init.jhp`입니다. 잠깐 써 볼 코드는
선택한 뒤 **Ctrl+Enter**를 누르세요. 선택 영역이 없으면 현재 줄을 실행합니다.
Jem은 프로젝트 디렉터리의 설정을 자동으로 읽지 않습니다.

**F5**는 [편집기 테마](appearance.md)도 다시 읽습니다. 화면 배치와 색상만
다시 적용하려면 **Alt+X** → `reload-theme`을 실행하세요.

Jem이 [확장 API](../../extensions/api.jhp)를 가져오고 명령과 단축키를 등록할
`jem`을 제공합니다. 아래 설정을 넣어 보세요.

```jihoop
command(jem, "shout", fn c => invoke(c, "uppercase", format(c.mem, f"{c.text}!")))
command(jem, "line-number", fn c => insert(format(c.mem, c.line)))
command(jem, "location", fn c => message(c.path))
bind(jem, "C-b", "shout")
bind(jem, "M-t", "toggle-terminal-panel")
bind(jem, "M-s", "save-all-buffers")
command(jem, "build", fn c => terminal(c, [c.compiler, "build", "--offline"]))
bind(jem, "M-r", "build")
```

메모용 버퍼에서 `hello`를 선택하고 **Ctrl+B**를 누르면 `HELLO!`로 바뀝니다.
**Ctrl+Z**로 되돌리세요. 임시로 실행한 설정은 **F5**로 해제합니다.

저장소에서 창을 열지 않고 [전체 예제](@/init.jhp)를 확인하려면
`out/jem --check-config examples/init.jhp`를 실행하세요. 이 명령은 파일의
최상위 코드를 실행해 명령과 단축키 등록을 검사합니다. 평소 쓰는 설정 파일은
읽지 않으며 등록된 명령을 호출하지 않습니다. 사용자 권한으로 실행되므로
신뢰하는 코드만 불러오세요.

Jihoop은 설정을 불러올 때 콜백 코드도 검사합니다. 현재 줄이나 선택 영역이
비어 있을 수 있으므로 첫 바이트를 `c.text[0]`으로 읽기 전에 `c.text.len > 0`인지
확인하세요. 설정을 다시 불러올 때 컴파일이 실패하면 기존 단축키가 유지됩니다.

## 인자와 실행 환경

콜백은 `*Context`를 받아 `Reply`를 돌려줍니다. 긴 명령은
`fn my_command(c: *Context) -> Reply { ... }`처럼 함수를 따로 정의하고
`command(jem, "my-command", my_command)`로 등록할 수 있습니다.

- `c.text`에는 선택 영역 그대로 또는 끝의 LF나 CRLF를 뺀 현재 줄이 들어
  있습니다. `c.newline`은 Enter를 눌렀을 때 들어가는 줄바꿈입니다.
  기본 명령 `duplicate-line`은 선택 영역 끝에 줄바꿈이 없을 때 이 값을 씁니다.
  `edit(text)`는 그 범위를 교체합니다. `insert(text)`는 커서 위치에 삽입하거나
  선택 영역을 교체하고 `message(text)`는 안내를 표시합니다.
- `c.path`, `c.line`, `c.selected`, `c.modified`는 명령을 요청한 시점의 경로,
  1부터 시작하는 줄 번호, 선택 여부와 수정 여부입니다. 표시 이름이나 저장
  경로를 바꿔도 `c.buffer_id`는 유지됩니다. `format(c.mem, ...)`으로 만든 문자열은
  명령의 응답을 보낼 때까지 유효합니다.
- `invoke(c, name, text)`로 다른 확장 명령에 새 입력을 넘깁니다.
  `terminal(c, argv)`는 새 터미널을 요청하며 공간이 있으면 아래 패널을 엽니다.
  실행 파일을 포함해 최대 128개 문자열을 각각 전달하세요. NUL은 허용하지
  않으며 셸 확장 없이 인자를 그대로 전달합니다. `c.compiler`는 확장을 읽은
  Jihoop 실행 파일입니다.

기본 명령과 확장 명령 모두 `C-`, `C-S-`, `M-` 뒤에 영문 소문자 하나를 붙인
단축키에 연결할 수 있습니다. `M-x`, `C-p`, `C-g`는 예약된 키입니다. 같은 키에는
마지막에 연결한 명령을 사용합니다. [기본 명령](../../extensions/defaults.jhp)을 참고하세요.

## 모드와 연속 단축키, 훅

[글쓰기 예제](@/writing.jhp)와 [notes.md](@/notes.md)를 함께 써 보세요.
`out/jem --check-config examples/writing.jhp`로 설정을 확인하고 두 파일을 엽니다.
예제 코드 전체를 선택해 **Ctrl+Enter**를 누르고 notes.md로 전환하세요.
**Alt+M**을 눌렀다 떼고 **Alt+T**를 누르면 아직 끝내지 않은 할 일이 보입니다.
**Alt+M** 다음 **Alt+P**는 미리보기를 켜고 끕니다. 저장할 때는 남은 할 일의
개수가 표시됩니다.

```jihoop
mode(jem, "markdown", [".mdown"])
bind_mode(jem, "markdown", "M-m M-o", "markdown-outline")
on_mode(jem, "markdown", "file-opened", "show-markdown-preview")
command(jem, "saved-line", fn c => message(format(c.mem, f"Saved at line {c.line}")))
on_mode(jem, "markdown", "after-save", "saved-line")
```

기본 모드는 `.md`와 `.markdown`에 `markdown`, `.jhp`에 `jihoop`, 그 외에는
`text`입니다. 영문 대소문자를 구분하지 않고 파일명과 일치하는 가장 긴 접미사를
고릅니다. 길이가 같으면 마지막 등록을 사용합니다. 모드별 단축키는 첫 키에
연결된 조합 전체에 대해 전역 단축키보다 우선합니다. `bind`와 `bind_mode` 모두
키를 한 번 또는 두 번 누르는 조합을 받습니다. 첫 키를 누르면 상태 줄에 이어서
누를 수 있는 키가 표시됩니다. **Esc**나 **Ctrl+G**로 취소하세요.

모든 모드에서 실행할 훅은 `on(jem, event, name)`으로, 특정 모드에서만 실행할 훅은
`on_mode`로 등록합니다. 훅에는 등록한 확장 명령과 내장 명령
`show-markdown-preview`, `hide-markdown-preview`, `show-file-explorer`,
`hide-file-explorer`를 연결할 수 있습니다. 위 설정은 Markdown 파일마다 처음 한 번
미리보기를 엽니다. 직접 닫은 뒤에는 탭을 전환해도 다시 열리지 않습니다.

| 이벤트 | 실행 시점 |
| --- | --- |
| `file-opened` | 확장이 준비된 상태에서 경로가 있는 텍스트 버퍼를 처음 활성화했을 때 |
| `buffer-enter` | 텍스트 탭을 선택하거나 다른 이름으로 저장해 경로가 바뀌거나 설정을 성공적으로 불러왔을 때 |
| `after-save` | 현재 텍스트 탭의 저장에 성공했을 때. 다른 이름으로 저장과 모두 저장도 포함합니다. |
| `after-change` | 현재 탭에서 편집한 뒤 150ms 동안 추가 입력이 없을 때. 실행 취소와 다시 실행도 포함합니다. |

현재 탭에서 대기 중인 같은 이벤트는 합쳐서 처리하고, 편집기가 준비되면 등록
순서대로 실행합니다. 탭을 전환하면 이전 탭의 대기 작업은 폐기합니다. 훅은 안내,
원문 강조 또는 이동 패널을 반환할 수 있습니다. 편집 결과는 `file-opened`,
`buffer-enter`, `after-save`에서만 받습니다. Jem은 훅에서 보낸 터미널 실행
요청을 거부합니다. 설정 코드 자체는 사용자 권한으로 실행됩니다.

훅을 해제하려면 `on`, `on_mode`에 쓴 것과 같은 인자를 각각 `off`, `off_mode`에
전달하세요. 예를 들어 Markdown 자동 강조를 끄려면 `"markdown"` 모드의
`"buffer-enter"`와 `"after-change"`에서 `"markdown-highlight"`를 해제합니다.

## 직접 만든 모드에서 원문 강조하기

이 예제는 `.memo` 파일에서 `TODO`를 찾아 강조합니다. `한글 TODO`를 입력한 뒤
실행 취소를 눌러 보세요. 강조는 원문이나 커서, 실행 취소 기록을 바꾸지 않습니다.

```jihoop
import std.text as memo_text
fn mark_tasks(c: *Context) -> Reply {
    var marks = faces.styles(c.mem)
    let source = c.text
    for i, ch in source {
        if faces.full(&marks) { break }
        if ch == 'T' && memo_text.starts_with(source[i..], "TODO") {
            faces.span(&marks, i, i + 4, faces.Task)
        }
    }
    faces.apply(&marks)
}
mode(jem, "memo", [".memo"])
buffer_command(jem, "mark-tasks", mark_tasks)
on_mode(jem, "memo", "buffer-enter", "mark-tasks")
on_mode(jem, "memo", "after-change", "mark-tasks")
```

응답은 현재 버퍼의 이전 강조를 교체합니다. 빈 목록을 반환하면 강조가 사라집니다.
원문 순서대로 겹치지 않는 UTF-8 바이트 범위를 지정하세요. 끝 위치는 포함하지
않으며 CRLF를 나눌 수 없습니다. 결합 문자는 첫 바이트의 스타일로 한꺼번에 그립니다.
Jihoop 내장 구문 색상이 우선합니다.

최대 7,281개 범위를 지정할 수 있습니다. `faces.full`로 한도에 도달했는지 확인하세요.
스타일은 `Title`, `Strong`, `Emphasis`, `Muted`, `Keyword`, `Literal`, `Link`,
`Strike`, `Quote`, `Task`, `Checked`입니다. 구문 트리를 따라가는 예제는
[Markdown 강조 확장](../../extensions/markdown_faces.jhp)에서 볼 수 있습니다.

## 버퍼 전체와 이동 패널

`buffer_command(jem, name, callback)`으로 등록하면 저장 전 버퍼 전체를
`c.text`로 받습니다. 이때 `edit`는 문서 전체를 교체하며 한 번에 실행 취소할 수
있습니다. `insert`는 커서나 선택 영역에 적용됩니다. 확장에서도
`markdown.parse(c.mem, c.text)`로 문서 구조를 읽을 수 있습니다.

- `c.point`, `c.mark`, `c.start`는 커서, 선택 기준점, `c.text` 시작점의 위치입니다.
  버퍼 처음을 0으로 하는 UTF-8 바이트 단위이며 CRLF는 두 바이트로 셉니다.
  `c.version`은 문서 버전입니다.
- `c.mode`는 현재 파일 모드입니다. `c.event`에는 훅 이름이 들어가며 직접 명령을
  실행한 경우에는 빈 문자열입니다.
- `var p = panel(c.mem, "Bookmarks")`로 패널을 만들고 목적지마다
  `row(&p, label, depth, offset)`을 호출한 뒤 `show(&p)`를 반환하세요.
  제목과 항목은 한 줄짜리 UTF-8 문자열이어야 합니다. 빈 문자열과 제어 문자는
  사용할 수 없습니다. 깊이는 0~32이며 위치는 커서를 둘 수 있는 지점이어야
  합니다. 원문이 바뀌면 패널을 갱신한 뒤 이동할 수 있습니다.
- `show_live(&p)`를 반환하면 자동으로 갱신되는 패널이 됩니다. 마지막 편집에서
  220ms가 지나면 Jem은 `c.event`를 `"panel-refresh"`로 설정해 같은 명령을
  다시 실행합니다. 갱신 중에는 원문을 변경하거나 키보드 포커스를 가져가지
  않습니다. 패널을 닫으면 갱신도 중단됩니다.

## 커서 이동과 범위 편집

선택 영역이 없는 상태에서 **Alt+X**로 아래 명령을 실행해 보세요. 첫 번째는
현재 줄을 선택하고 두 번째는 버퍼 맨 앞으로 이동합니다. 세 번째는 현재 줄이나
선택 영역 앞에 인용 기호를 붙입니다.

```jihoop
command(jem, "select-line", fn c => select_range(c, c.start, c.start + c.text.len))
buffer_command(jem, "start-of-notes", fn c => jump_to(c, 0))
command(jem, "quote-line", fn c => replace_range(c, c.start, c.start, "> "))
```

위치는 버퍼의 처음부터 센 UTF-8 바이트입니다. `select_range(c, mark, point)`는
두 번째 위치에 커서를 둡니다. 첫 번째 위치보다 앞이어도 됩니다.
`jump_to(c, point)`는 선택을 해제하고 이동합니다. 두 명령의 이동 기록은
**Alt+←**와 **Alt+→**로 오갈 수 있습니다.

`replace_range(c, start, end, text)`는 입력받은 원문 안에서 `[start, end)`를
교체합니다. 빈 범위에는 텍스트를 삽입합니다. 커서와 선택 영역은 기존 텍스트를
따라가며 교체된 부분 안의 위치는 그 부분의 시작점으로 옮겨집니다. 실행 취소로
둘 다 복원합니다. 교체할 텍스트는 최대 65,528바이트입니다.

세 응답은 사용자가 직접 명령을 실행했을 때만 적용합니다. 한 글자를 이루는 문자
사이나 CRLF 중간의 위치는 거부합니다. 대기 중에 원문이나 선택 영역이 바뀌어도
결과를 폐기합니다. 실제 사용 예는 [Markdown 명령](../../extensions/outline.jhp)을
참고하세요.

## 단축키 다시 읽기

Jem은 기본 명령과 사용자 설정, 선택한 코드를 새 `jihoop run --offline -`
프로세스에 전달합니다. 성공하면 이전 상태를 교체하고 실패하면 기존 단축키를
유지합니다. 왼쪽 아래 점은 실행 중 금색, 준비되면 초록색, 작업 프로세스가
없으면 회색입니다. 안전 모드에서는 이 점이 보이지 않습니다.

한 번에 명령 하나를 실행합니다. 기본값, 단축키, 접미사와 훅을 포함해 128개까지
등록할 수 있습니다. 이름은 공백 없이 출력 가능한 ASCII 1~80바이트입니다.
설정 파일과 일반 명령의 입력 및 응답은 각각 64 KiB까지입니다. 버퍼 전체 명령은
최대 8 MiB의 텍스트를 받아 편집할 수 있습니다. 패널과 강조, 안내, 터미널 인자의
한도는 64 KiB입니다. 훅이나 패널 갱신이 끝날 때까지 사용자가 실행한 명령 하나를
대기시킬 수 있습니다. 그사이에 탭, 경로, 원문이나 선택 영역이 바뀌면 대기 중인
명령을 버립니다. **Ctrl+G**로 실행 중인 명령을 멈출 수 있습니다.
취소하거나 3초를 넘겨 중단되면 **F5**로 다시 불러오세요.
