# Jem 꾸미기

탭과 사이드바의 위치, 터미널 분할 방향, 명령 목록의 배치는 `apps.jem`에서
정합니다. 공통 테마의 `base`를 바꿔도 이 배치는 유지됩니다. 생략한 항목은
어떤 테마에서나 Jem의 기본값을 씁니다.

실행 중에 **Alt+X** → `load-theme`을 선택하고 이름이나 JSON 경로를 입력한 뒤
**Enter**를 누르면 새 테마를 쓸 수 있습니다. 임시로 다른 테마를 써 보거나
파일을 고친 다음에는 `reload-theme`으로 선택해 둔 테마를 다시 읽으세요.
`load-theme`에서 아무것도 입력하지 않고 **Enter**를 누르면 처음 실행할 때의
설정으로 돌아갑니다. 저장하지 않은 글과 실행 취소 기록, 실행 중인 셸은 유지됩니다.

`theme-iris`와 `theme-light`는 Jem의 기본 배치를 쓰는 내장 테마를 임시로
불러옵니다. `--check-theme 이름|파일`은 창을 열지
않고 JSON, 참조한 파일, 내장 터미널에 따로 지정한 테마를 검사합니다.
이때 `init.jhp`를 읽거나 셸을 실행하지 않습니다.

## 테마 선택 순서

Jem은 아래에서 처음 찾은 설정을 사용합니다.

1. `--theme 이름` 또는 `--theme 경로`
2. `JEM_THEME`
3. `$XDG_CONFIG_HOME/jem/theme.json`
4. `GUI_THEME`
5. `$XDG_CONFIG_HOME/gui/theme.json`
6. `iris`

기본 설정 디렉터리는 `~/.config`입니다. 내장 테마 이름을 쓰거나
`$XDG_CONFIG_HOME/gui/themes/이름/theme.json`에 설치한 테마를 이름으로
지정할 수 있습니다. 설정 파일의 `theme` 항목에도 내장 테마나 설치한 테마의
이름을 쓸 수 있습니다. 이미지와 글꼴은 테마 파일이 있는 디렉터리를 기준으로
찾습니다. 프로젝트의 테마는 직접 선택해야 적용됩니다.

Jem만 바꾸려면 `~/.config/jem/theme.json`에 저장하세요. 공용 설정에서는
`overrides.jem`에 Jem 전용 기본 테마, 색상, 글꼴, 아이콘, 그리기 규칙을 지정합니다.

## 화면 배치

`apps.jem`의 모든 항목은 생략할 수 있습니다. 알 수 없는 키, 한 목록 안의
중복 항목, 범위를 벗어난 값이 있으면 오류를 표시합니다.

| 항목 | 값과 동작 |
| --- | --- |
| `tabs` | `top`, `bottom`, `left`, `right`, `hidden`. `hidden`은 탭과 도구 모음을 함께 숨깁니다. |
| `tab_width` | 세로 탭의 너비는 160~360px이며 기본값은 184입니다. 좁은 창에서는 잠시 위쪽에 가로로 놓입니다. |
| `tab_height` | 세로 탭의 행 높이는 28~72px이며 기본값은 36입니다. 창이 낮으면 활성 탭이 보이도록 줄입니다. |
| `tab_indicator` | `block`(기본값), `line`, `plain`, `raised` 중 하나를 고릅니다. |
| `tab_close` | 활성 탭의 닫기 버튼 표시 여부입니다. 기본값은 `true`입니다. 숨겨도 **Ctrl+W**는 동작합니다. |
| `raised_controls` | 도구 모음과 Git의 버튼을 입체로 표시하고 탐색기와 중앙 명령 목록의 선택 영역에 테두리를 그립니다. 기본값은 `false`입니다. |
| `mode_badge` | 간결한 상태줄이나 항목을 직접 지정한 상태줄의 모드에 배경을 넣습니다. 기본값은 `false`입니다. |
| `toolbar` | `new`, `explorer`, `markdown`, `terminal`, `git`, `buffers`, `commands` 중 표시할 버튼을 원하는 순서로 나열합니다. `[]`를 쓰면 탭만 남습니다. |
| `sidebar`, `sidebar_width` | `left` 또는 `right`, 164~960px. **Alt+E**로 열고 안쪽 경계를 끌어 크기를 바꿀 수 있습니다. |
| `row_height` | 파일 목록과 문서 개요의 행 높이를 24~60px로 설정합니다. |
| `palette` | `center`는 창 가운데 검색창 아래에, `bottom`은 하단 입력창 위에 명령 목록을 엽니다. 방향키는 보이는 순서대로 움직입니다. |
| `status` | `classic`, `compact`, `hidden` 또는 `left`와 `right` 중 하나 이상에 목록을 채운 객체를 씁니다. |
| `font_size`, `line_gap` | 본문 글자 크기는 10~34px, 행 사이에 추가할 간격은 0~16px입니다. **Ctrl+0**으로 설정한 크기로 돌아갑니다. |
| `column_width` | 줄 번호를 포함해 본문 폭을 260~2400px로 제한하고 가운데에 둡니다. 기본값 `0`은 전체 폭을 사용합니다. 긴 줄은 가로로 스크롤합니다. |
| `document_padding` | 본문 둘레에 0~144px의 여백을 둡니다. 편집 영역이 작아지면 여백도 줄어듭니다. |
| `line_numbers`, `indent_guides`, `highlight_line` | 줄 번호, 들여쓰기 안내선, 현재 줄 강조를 각각 `true`나 `false`로 정합니다. |
| `background_image`, `image_opacity` | 로컬 이미지 경로와 0~100 사이의 불투명도입니다. 기본값은 18입니다. 이미지는 소스 영역을 채우고 스크롤해도 고정됩니다. |
| `terminal_panel`, `terminal_percent` | `bottom` 또는 `right`, 20~75%. 폭이 좁으면 편집기 아래로 옮깁니다. **Ctrl+Shift+백틱**으로 분할 패널을 여닫습니다. |
| `terminal_theme` | `inherit`, `jterm`, 내장 테마, 설치한 이름, JSON 경로 중 하나입니다. |
| `colors` | 아래 표에 있는 편집기 전용 색상입니다. |

상태 표시줄에는 `mode`, `file`, `modified`, `position`, `selection`,
`encoding`, `size`, `zoom`, `theme`을 원하는 순서로 넣으세요. 창이 좁으면
맨 오른쪽 항목부터 공간을 확보합니다. 상태 표시줄을 숨겨도 입력창, 확인
메시지, 이미지 조작 버튼은 필요할 때 표시됩니다. Git 작업공간은 창 너비를
모두 쓰기 위해 잠시 위쪽 탭으로 전환합니다. 모든 버튼을 숨겨도 **Alt+X**와
**Alt+B**는 그대로 사용할 수 있습니다.

## 색상, 글꼴, 아이콘

공통 `colors`에서 `background`, `surface`, `text`, `selected`,
`accent` 등의 색상을 `#RGB` 또는 `#RRGGBB`로 지정합니다. 아래 항목은
`apps.jem.colors`에 넣으세요.

| 영역 | 항목 |
| --- | --- |
| 편집기 | `caret`, `current_line`, `guide`, `gutter`, `match` |
| Jihoop과 Markdown 코드 블록 | `keyword`, `value`, `literal`, `comment`, `declaration`, `punctuation` |
| Markdown 미리보기 | `heading`, `link`, `quote`, `code`, `math` |
| Git 변경 내역 | `added`, `removed` |

최상위 `font`에 인터페이스 글꼴을, `mono_font`에 편집용 고정폭 글꼴을
지정합니다. `mono_font`가 `JEM_FONT`보다 우선합니다. `icons`에서 아이콘 이름마다
이미지 경로를 지정합니다.

공통 `controls`는 버퍼 선택 창과 같은 GUI 위젯에 적용됩니다. Jem의 탭 모양은
`apps.jem.tab_indicator`에서 정합니다. 입체 버튼의 그림자 높이는 `metrics.depth`로,
버튼에서 손을 뗄 때의 애니메이션 시간은 `metrics.motion_ms`로 지정합니다.
시간을 0으로 설정하면 애니메이션이 꺼집니다.

## 그리기 규칙

`parts`에서 `jem.tab`, `jem.tool`, `jem.command`로 탭, 도구 모음 버튼, 명령 목록의
행 배경을 각각 지정합니다. 탭 닫기를 비롯한 기존 동작과 클릭 영역은 유지됩니다.

각 규칙에는 `layers` 배열이 필요합니다. 배열 순서대로 그리며 빈 배열은 배경을
그리지 않습니다. `inset`은 왼쪽, 위, 오른쪽, 아래 순으로 내용의 여백을 지정하고
`ink`는 전경색을 정합니다. 각 레이어는 `fill`, `edge`, `size`, `inset`, `opacity`,
`radius`, `stroke`, `path`, `when`을 지원합니다. 세 항목 모두 `selected`, `hover`,
`focused` 상태에 따라 다르게 그릴 수 있습니다. 탭과 도구 모음은 `pressed`도
지원하며 탭의 `accent`는 저장하지 않은 변경을 나타냅니다.

## 셸을 유지한 채 테마 바꾸기

내장 터미널은 기본적으로 Jem의 테마와 고정폭 글꼴을 이어받습니다.
`terminal_theme`에 `jterm`을 쓰면 `JTERM_THEME`을 비롯한 독립 실행형
터미널의 설정을 따릅니다. 테마 이름이나 JSON 경로를 넣어 원하는 터미널
테마를 따로 지정할 수도 있습니다. 별도 테마에서는 `apps.jterm`에 지정한
색상표, 커서, 안쪽 여백과 배경이 적용됩니다. 탭과 패널의 배치는 Jem이 정합니다.

## 변경 적용

테마 파일을 고친 뒤 **Alt+X** → `reload-theme`을 실행하세요. 텍스트 편집기에서
**F5**를 누르면 신뢰하는 [Jihoop 확장](extensions.md)도 다시 읽습니다.
테마에 문제가 있으면 이전 화면을 유지하고 하단과 표준 오류에 이유를 표시합니다.
처음 실행할 때 테마를 읽지 못하면 Iris로 열고, 다시 읽을 때 원래 설정을 재시도합니다.

테마 JSON은 명령을 실행할 수 없습니다. `--safe-mode`에서는 확장과 언어
서버를 끈 상태로 테마를 사용할 수 있습니다.
