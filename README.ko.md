# Jem 0.12.0

[사용 설명서](https://jihoop-lang.github.io/jem/ko/) · [English](README.md) · [확장 예제](examples/init.jhp) · [테스트 계획](tests/main.jhp)

Jem은 Jihoop으로 만든 리눅스용 편집기입니다. 한 창에서 텍스트와 [이미지](#이미지),
메모용 버퍼, 대화형 터미널을 오가며 작업할 수 있습니다. 빌드나 에이전트가
실행되는 동안 [여러 저장소의 Git 변경 사항](#git-작업공간)을 검토할 수 있습니다. 실행 중에도
Jihoop 코드로 명령과 단축키를 바꿀 수 있습니다. gui가 Wayland,
Vulkan, 클립보드와 한글 입력기를, jterm이 터미널 세션을 담당합니다.

**Alt+E**로 [파일 탐색기](#파일-탐색기)를, **Ctrl+Shift+M**으로 [Markdown 미리보기](#markdown-미리보기)를 엽니다.
**Alt+B**로 [버퍼 선택 창](#버퍼)을 열고 이름이나 경로로 검색하세요.
**Alt+X**를 누르면 명령과 현재 설정된 단축키를 찾을 수 있습니다.

Jihoop을 처음 배운다면 [빠른 수정](#빠른-수정-체험하기)을 써 보세요.
오류가 난 이유를 읽고 컴파일러가 제안한 변경을 적용 전에 확인할 수 있습니다.

![파일 세 개를 열고 init.jhp에서 확장 명령을 편집하는 화면](examples/jem.png)

## Jihoop으로 설치하기

Jem 0.12.0을 설치하거나 빌드하려면 Git과
[Jihoop main](https://github.com/jihoop-lang/jihoop/tree/main)을 `PATH`에 추가하세요.
Git에서 바로 설치하려면 `jihoop install jem` 또는
`jihoop install https://github.com/jihoop-lang/jem.git`을 실행하세요.
로컬에서 작업한 버전을 설치하려면 Jem 저장소에서 다음 명령을 실행합니다.

```sh
jihoop install .
export PATH="$HOME/.local/bin:$PATH"
jem
```

Jihoop Gori와 Gori Mono, 기본 확장이 함께 설치됩니다. 확장과 언어 서버는 Jihoop으로
실행합니다. 둘 다 끄려면 `jem --safe-mode`를 사용하세요. 특정 컴파일러를
사용하려면 `JIHOOP`에 실행 파일 경로를 지정하세요.

## 소스에서 실행하기

저장소를 나란히 내려받은 Jihoop Project 루트에서 실행합니다.

```sh
export PATH="$PWD/jihoop/out:$PATH"
(cd jem && jihoop fetch --local markdown ../markdown --local canvas ../canvas --local compress ../compress --local image ../image --local gui ../gui --local tui ../tui --local jterm ../jterm)
jihoop -C jem build --offline
jem/out/jem --check-config jem/examples/init.jhp
jem/out/jem jem/examples/init.jhp jem/examples/hello.jhp
```

[init.jhp](examples/init.jhp)에서 **Ctrl+A**와 **Ctrl+Enter**를 차례로
누르세요. 왼쪽 아래 점이 초록색이 되면 **Ctrl+Tab**으로 [hello.jhp](examples/hello.jhp)에
이동하세요. **Alt+R**을 누르면 소스 아래에 터미널이 열리고 예제가 실행됩니다.
이 단축키는 예제 설정에 들어 있습니다. **Alt+T**로 패널을 숨길 수 있고
**F5**로 임시 설정을 해제할 수 있습니다.

Linux x86-64 또는 AArch64에서 glibc 2.34 이상, libxkbcommon, Vulkan 1.1과
Wayland 세션을 사용합니다. [project.jhp](project.jhp)에 지정한 Git 의존성은
각 저장소의 `main` 브랜치를 사용합니다. Jem 디렉터리에서
`jihoop fetch`를 실행하면 공개 저장소의 최신 커밋을 받습니다. 개발 빌드는 빌드에 사용한 Jihoop을 실행 파일 옆에 연결합니다.
`JIHOOP`이 우선하며 둘 다 없으면 `PATH`에서 찾습니다.
화면의 메뉴와 버튼은 Jihoop Gori를 씁니다. 편집기와 내장 터미널은 한글 한 글자를
두 칸에 그리는 Gori Mono와 내장 컬러 이모지를 공유합니다.
`JEM_FONT`로 다른 고정폭 TrueType 글꼴을 지정할 수 있습니다. 더 많은 이모지가
필요하면 `JIHOOP_GUI_EMOJI_FONT`에 TrueType 윤곽선 글꼴 경로를 지정하거나
`JIHOOP_GUI_SYSTEM_EMOJI=1`로 PangoCairo를 통한 시스템 글꼴 사용을 켜세요.
`jihoop test emoji/terminal`로 전용 jway 화면에서
이모지 색상과 복사를 확인할 수 있습니다.

## 테마

`--theme 이름|파일`로 창마다 테마를 고르거나 `~/.config/jem/theme.json`에 저장하세요.
`--check-theme 이름|파일`로 창을 열지 않고 설정을 검사할 수 있습니다.
공통 테마와 별개로 `apps.jem`에서 배치를 정하고 `parts`에서 탭과 도구 모음,
명령 목록을 그리는 방식을 지정합니다.

**Alt+X** → `load-theme`으로 이름이나 경로를 선택하고 파일을 고친 뒤
`reload-theme`으로 다시 적용하세요. 편집기에서
**F5**를 누르면 신뢰하는 확장도 다시 읽습니다. 테마를 찾는 순서와 아이콘,
배치 설정은 [Jem 꾸미기](docs/ko/appearance.md)를 참고하세요.
`jihoop test appearance`로 배치와 재적용을, `jihoop test themes_ui`로
전용 화면에서의 동작을 검사합니다.

## Markdown 미리보기

Jem 저장소에서 `jem --markdown-preview . examples/notes.md`를 실행하면 파일
트리와 미리보기를 함께 볼 수 있습니다. 텍스트 탭에서 **Ctrl+Shift+M**을 누르거나
상단의 분할 아이콘을 클릭하세요. **Alt+X** → `toggle-markdown-preview`로도
열고 닫을 수 있습니다. 탭마다 설정을 기억합니다. 구분선을 끌면 너비가 바뀝니다.
사이드바 오른쪽 공간이 580px보다 좁아지면 미리보기가 잠시 숨겨집니다.
창을 넓히거나 사이드바를 닫으면 다시 나타납니다.

텍스트 탭에서 **F11**을 누르면 창이 좁아도 미리보기를 전체화면으로 볼 수
있습니다. 미리보기 오른쪽 위 **×** 옆의 확대 아이콘을 눌러도 됩니다.
**Esc**나 **F11**을 누르면 이전 배치로 돌아갑니다. **×**는 미리보기를 닫습니다.

원문이나 미리보기 위에서 **Ctrl**을 누른 채 휠을 굴리면 해당 영역의 글자 크기가
바뀝니다. 키보드로는 **Ctrl+=**로 확대하고 **Ctrl+-**로 축소합니다.
**Ctrl+0**으로 기본 크기를 복원합니다. 원문 글자 크기는 모든 텍스트 탭에
적용되고 미리보기 배율은 탭마다 따로 기억합니다.

미리보기에서 글자를 드래그한 뒤 **Ctrl+C**를 누르거나 **Copy**를 클릭하세요.
링크는 화면에 보이는 문구만 복사합니다. Markdown 서식 기호와 화면 너비에 따른
자동 줄바꿈은 제외합니다. 드래그 중 위아래 가장자리에 포인터를 두면 화면이
스크롤되면서 선택 영역이 늘어납니다. **Shift+클릭**으로 선택 끝을 조정할 수
있습니다. 클립보드 한도는 256 KiB입니다.

미리보기에서 글자를 선택했거나 전체화면을 연 상태에서 **Ctrl+A**는 미리보기
전체를 선택하고 **Page Up/Down**은 한 화면씩 이동합니다. 분할 화면에서는
**Esc**를 누르거나 원문을 클릭하면 다시 편집할 수 있습니다.

![원문 오른쪽의 Markdown 미리보기에서 문단을 선택하면 상단에 Copy 버튼이 나타납니다](examples/markdown-preview.png)

저장하기 전에도 입력한 내용이 반영됩니다. Folio와 같은
[Markdown 파서](https://github.com/jihoop-lang/markdown)를 사용합니다.
미리보기는 커서를 따라가며 휠로 따로 스크롤할 수도 있습니다. 문단을 클릭하면
원문으로, `#heading` 링크를 클릭하면 같은 문서의 해당 제목으로 이동합니다.
할 일의 체크박스를 누르면 원문도 바뀌며 **Ctrl+Z**로 되돌릴 수 있습니다.
다른 링크를 누르면 원문에서 해당 위치로 이동합니다. 브라우저는 열지 않습니다.

제목, 인용문, 목록, 강조, 표와 코드 블록을 창 안에 그립니다. 수식은 TeX 표기 그대로
보여 줍니다. 원문이 1 MiB를 넘거나 파싱 또는 화면 배치 한도에 이르면 **Partial**이
표시됩니다. 원문 전체는 계속 편집할 수 있습니다.
파일이 있는 디렉터리 아래의 상대 경로 이미지는 최대 8개까지 표시합니다.
외부 주소, 절대 경로, 상위 폴더 경로, 심볼릭 링크는 대체 텍스트로 보여 줍니다.
메모용 버퍼와 안전 모드에서도 대체 텍스트를 사용합니다.
각 이미지는 4 MiB와 2,097,152픽셀, 전체는 4,194,304픽셀까지 허용합니다.
움직이는 이미지는 첫 프레임만 표시합니다.

확장을 켜면 [Jihoop 명령](extensions/markdown_faces.jhp)이 원문에서도 제목과 링크,
코드, 할 일을 강조합니다. 탭을 열거나 입력을 잠깐 멈추면 실행됩니다. 1 MiB가
넘는 버퍼는 건너뛰고 최대 7,281개 범위를 강조합니다. 안전 모드에서는 Markdown
미리보기를 쓸 수 있고 원문 강조와 목차는 꺼집니다.

### 문서 목차

`jem --markdown-preview examples/outline.md`로 [커피 레시피 예제](examples/outline.md)를 여세요.
확장이 켜져 있으면 `.md` 또는 `.markdown` 탭에서 **Ctrl+Shift+O**로 목차를 엽니다.
다른 텍스트 탭에서도 **Alt+X** → `markdown-outline`을 실행할 수 있습니다.
[목차 확장](extensions/outline.jhp)은 미리보기와 같은 파서로 아직 저장하지 않은
제목까지 읽습니다. 코드 블록 안에 적힌 제목 예시는 건너뜁니다.

![목차에서 고른 제목을 원문과 미리보기에서 함께 확인하는 화면](examples/markdown-outline.png)

**↑**, **↓** 또는 **J**, **K**로 항목을 고릅니다. **←**는 상위 제목으로,
**→**는 첫 하위 제목으로 이동합니다. **Enter**, **Space** 또는 클릭으로 원문에
이동하고 **Alt+←**로 돌아올 수 있습니다. **Esc**나 **Tab**으로 편집기에 포커스를
돌려줍니다. 입력을 잠깐 멈추면 목차가 자동으로 갱신됩니다. 흐리게 보이는 항목은
최신 원문을 기다리고 있습니다. 즉시 갱신하려면 목차 상단을 클릭하고 **R**을
누르세요. **Q**나 **×**로 닫으면 이전 사이드바로 돌아갑니다.
**Alt+E**로 파일 트리를 열 수도 있습니다.

아래 단축키는 미리보기와 목차를 모두 닫아도 동작합니다. 아직 저장하지 않은
원문의 현재 줄을 기준으로 합니다. 제목 이동이나 절 선택 후 **Alt+←**로 이전
위치와 선택 영역을 복원합니다. 할 일 체크는 **Ctrl+Z**로 되돌립니다.

| 단축키 | 동작 | Alt+X 명령 |
| --- | --- | --- |
| Alt+J | 다음 제목으로 이동 | `markdown-next-heading` |
| Alt+K | 이전 제목으로 이동 | `markdown-previous-heading` |
| Ctrl+Shift+A | 하위 제목까지 포함해 현재 절 전체 선택 | `markdown-select-section` |
| Ctrl+Shift+X | 커서를 유지하며 현재 줄의 할 일 체크 전환 | `markdown-toggle-task` |

## 파일 탐색기

현재 폴더를 둘러보려면 `jem .`을 실행하세요. `jem . README.md`는 왼쪽에
폴더 트리를 열고 파일 편집을 시작합니다. 첫 번째 인자로 디렉터리를 주면
트리의 최상위 폴더가 됩니다. 상대 경로, Git, 터미널은 여전히 실행 폴더를
기준으로 동작합니다. `--explorer`는 실행 폴더와 파일을 함께 엽니다.

![프로젝트 트리와 Jihoop 코드, 실행 중인 셸](examples/explorer.png)

**Alt+E** 또는 폴더 버튼으로 트리를 열고 닫습니다. 이미 열려 있는 트리로
이동하려면 **Alt+X** → `focus-file-explorer`를 실행하세요. 오른쪽 경계를
끌어 너비를 조절할 수 있습니다. 현재 파일이 트리에 표시되며 파일을 다시
열어도 저장하지 않은 편집 내용이 유지됩니다.

| 트리에서 누르는 키 | 동작 |
| --- | --- |
| ↑/↓ 또는 K/J | 항목 이동 |
| → / ← | 폴더 펼치기와 진입, 접기와 상위 폴더 이동 |
| Enter, Space 또는 클릭 | 파일 열기 또는 폴더 펼치기와 접기 |
| N | 현재 폴더에서 경로 입력. 새 파일은 저장할 때 생성 |
| . / R | 숨김 파일 표시 전환 또는 외부 변경 사항 새로 고침 |
| Esc 또는 Tab | 편집기나 셸로 복귀 |

펼친 폴더만 백그라운드에서 읽습니다. 심볼릭 링크와 특수 파일은 목록에
표시되지만 트리에서 열 수 없습니다.

## 버퍼

`jem [--buffer-title] [--explorer] [--markdown-preview] [--git] [--lsp] [--safe-mode] [--] [DIR] [FILE ...]`은 첫 번째 파일을 화면에 표시합니다.
이름이 하이픈으로 시작하는 파일 앞에는 `--`를 붙이세요. 파일을 지정하지
않으면 `*scratch*`가 열립니다. 안전 모드에서는 확장이 꺼지고 기본 버퍼와
터미널은 계속 쓸 수 있습니다. 텍스트 버퍼마다 편집 내용, 커서와 선택 영역,
스크롤 위치, 실행 취소와 다시 실행 기록이 유지됩니다. 같은 경로를 다시 열면
작업 중인 버퍼로 돌아갑니다.

Jem의 Wayland 앱 ID는 `io.github.jihoop-lang.jem`이며 기본 창 제목은
`Jem`입니다. `jem --buffer-title main.jhp`로 실행하면 창 전환 목록에
`main.jhp — Jem`이 나타납니다. 탭을 바꾸면 창 제목에도 현재 버퍼 이름이
표시됩니다. 직접 정한 이름이나 중복 이름을 구분하는 번호도 그대로 보입니다.
저장하지 않은 편집이 있으면 제목 앞에 `* `가 붙고 저장하거나 저장한 상태까지
실행 취소하면 사라집니다.

탭에 포인터를 올리면 상태 줄에 파일 경로가 나타납니다. 오른쪽 버튼은
순서대로 파일 탐색기, Markdown 미리보기, 터미널, Git, 버퍼 목록, 명령 목록을 엽니다. 버튼 위에 포인터를
올리면 단축키를 볼 수 있습니다. 창이 좁아져도 현재 탭은 계속 보이며
돋보기 버튼으로 명령 목록을 열 수 있습니다.

상태 줄에서 현재 줄과 열을 확인하세요. 공간이 충분하면 인코딩, 줄바꿈
방식과 선택한 바이트 수도 표시됩니다. 줄 양끝의 작은 화살표는 화면
밖에 글자가 더 있다는 뜻입니다.

| 키 또는 버튼 | 동작 | Alt+X 명령 |
| --- | --- | --- |
| Ctrl+N 또는 + | 새 메모용 버퍼 만들기 | `new-buffer` |
| Ctrl+O | 파일 또는 새 경로 열기 | `open-file` |
| Ctrl+Tab / Ctrl+Shift+Tab | 다음 또는 이전 버퍼로 순환 | `next-buffer` / `previous-buffer` |
| Alt+B 또는 Buffers | 이름이나 경로로 찾기 | `switch-buffer` |
| Ctrl+Shift+M | Markdown 미리보기 표시 전환 | `toggle-markdown-preview` |
| F11 | Markdown 미리보기 전체화면 전환 | `toggle-markdown-fullscreen` |
| Alt+E 또는 폴더 | 파일 탐색기 표시 전환 | `toggle-file-explorer` |
| Alt+G 또는 Git | 실행 폴더와 바로 아래 폴더의 Git 상태 열기 | `workspace-git` |
| 텍스트와 이미지에서 Ctrl+W, 어디서든 Ctrl+Shift+W 또는 × | 현재 버퍼 닫기 | `kill-buffer` |
| Ctrl+Q | 편집기 종료 | `quit` |

탭을 클릭하거나 **Alt+B**를 누르세요. 이름이나 디렉터리 일부를 입력하고
↑/↓와 Enter로 선택하거나 결과를 클릭합니다. Tab으로 이름을 완성합니다.
검색어 없이 Enter를 누르면 직전 버퍼로 돌아갑니다. 같은 이름에는 `<2>`처럼
번호가 붙습니다. **Alt+X**에서 `rename-buffer`를 실행하면 경로를 유지하면서
파일이나 터미널의 표시 이름을 바꿉니다. 빈 이름을 제출하면 기본값으로 돌아갑니다.

선택 창에는 파일명 아래에 폴더가 표시되고 저장하지 않은 변경과 터미널
상태도 보입니다. 버퍼에 별명을 붙였다면 별명 아래에 전체 경로가 나옵니다.
**Ctrl+A**로 검색어 전체를 선택하고 **Ctrl+U**로 지웁니다. **Escape**로
취소합니다. 마우스를 누른 채로 목록 순서가 바뀌어도 문서 ID를 따라가며,
누른 문서가 사라지면 버튼을 떼도 다른 문서가 열리지 않습니다.

![열린 파일 다섯 개를 표시하는 버퍼 선택 창](examples/picker.png)

금색 점은 저장하지 않은 변경을 뜻합니다. `save-all-buffers`는 경로가 있는
수정 파일을 저장하고 경로가 없는 메모는 남겨 둡니다. 충돌이 발생하면 해당
파일에서 멈춥니다. 수정한 버퍼나 실행 중인 세션을 닫으려면 닫기 동작을
반복하세요. 편집기를 종료할 때는 숨겨진 버퍼도 확인합니다. Escape로 경고를
취소합니다. 마지막 버퍼를 닫으면 새 메모용 버퍼가 남습니다.

### 열린 버퍼에서 본문 찾기

한 창에서 `examples/square.jhp`와 `examples/math.jhp`를 여세요.
`square.jhp`에서 **Alt+F**(`find-in-buffers`)를 누르고 `square`를 입력하면
처음 두 곳은 가져오기 구문과 호출문입니다. **End**를 누르고 **Enter**를
누르면 `math.jhp`의 함수 이름이 선택됩니다. **Alt+Left**로 원래 커서나
선택 영역으로 돌아가고, **Alt+Right**로 검색 결과를 다시 볼 수 있습니다.

![두 탭에서 한글을 검색한 모습. 준비물.md의 아직 저장하지 않은 줄도 표시됩니다.](examples/open-search.png)

현재 탭부터 검색하며 저장하지 않은 메모도 포함합니다. 선택한 텍스트로 시작하거나
**Ctrl+U**로 지운 뒤 다시 입력하세요. **Escape**로 취소할 수 있습니다.
`1024+`가 보이면 검색어를 더 입력해 결과를 좁히세요.

## 이미지

**Ctrl+O**로 그림을 열거나 실행할 때 텍스트 파일과 함께 지정하세요.
작업 공간 루트에서 다음 명령을 실행해 볼 수 있습니다.

```sh
jem/out/jem gui/examples/hello.png gui/examples/hello.jhp gui/examples/light.png
```

![Jem의 이미지 탭과 하단의 크기 표시 및 확대·축소 버튼](examples/images.png)

파일 내용으로 PNG, JPEG, GIF, BMP, QOI, 정지 무손실 WebP를 판별합니다.
읽기 전용 탭마다 배율, 이동 위치와 재생 상태를 기억합니다. 투명한 부분은
체크무늬로 표시합니다. 64 MiB 이하의 일반 파일을 가로와 세로 각각
8,192픽셀까지 열 수 있습니다. 확장자가 이미지 형식이어도 새 경로나
유효한 UTF-8 텍스트 파일은 편집할 수 있습니다.

JPEG, PNG, 무손실 WebP 사진은 EXIF 방향을 반영해 표시합니다.
상태 표시줄의 크기와 화면 맞춤, 100% 보기 모두 표시된 방향을 기준으로
합니다. 사진을 열어도 파일 내용은 바뀌지 않습니다.

| 조작 | 동작 |
| --- | --- |
| 휠 또는 + / − | 포인터 위치 또는 화면 중앙을 기준으로 확대·축소 |
| 드래그 또는 방향키 | 확대한 이미지 이동 |
| 0 또는 F | 창이나 터미널 패널 크기에 맞춰 표시 |
| 1 | 100%로 표시 |
| Space | GIF 일시정지·재생 또는 정지 이미지의 화면 맞춤·100% 전환 |

하단 상태 표시줄의 버튼을 클릭해도 됩니다. 보이지 않는 애니메이션은 재생을
멈춥니다. 편집 명령, 확장의 텍스트 교체와 저장은 이미지 파일을 변경하지
않습니다. [내장 터미널](https://github.com/jihoop-lang/jterm#inline-images)에서도
이미지를 볼 수 있습니다. jterm이 PATH에 있으면 셸에서
`jterm --imgcat hello.png`를 실행하세요.

## Git 작업공간

저장소들이 모여 있는 상위 폴더에서 `jem/out/jem --git`을 실행하세요.
이미 편집기나 터미널을 쓰고 있다면 **Alt+G**를 누르세요.
안전 모드에서도 **Alt+X** → `workspace-git`을 쓸 수 있습니다.
Jem은 PATH에 있는 Git을 사용합니다. Git은 설정된 필터, 훅, 인증 도우미를
실행할 수 있으므로 신뢰하는 작업공간에서 사용하세요.

![예시 작업 트리 14개와 한글이 포함된 diff를 보여주는 Jem](examples/git.png)

Jem을 실행한 폴더와 바로 아래 폴더에서 저장소를 찾습니다. 숨김 폴더와
연결된 Git 작업 트리도 포함하며 디렉터리 심볼릭 링크는 따라가지 않습니다.
Git 화면을 열어 두면 조회가 끝나고 약 2초 뒤에 백그라운드에서 다시 조회합니다.
**G**를 누르면 바로 새로고침합니다. 앞서거나 뒤처진 커밋 수는 로컬에 기록된
업스트림을 기준으로 계산합니다. 최신 원격 정보가 필요하면 터미널에서 fetch하세요.

| 키 | 동작 |
| --- | --- |
| ↑/↓ 또는 K/J, Enter | 이동하고 저장소를 펼치거나 파일 diff를 확대합니다. |
| D, 방향키, Esc | 상세 화면을 확대하고 스크롤한 뒤 돌아옵니다. 휠은 포인터 아래 영역에 적용됩니다. |
| O | 선택한 파일을 엽니다. 이미 열린 버퍼의 미저장 편집 내용은 유지합니다. |
| F | 전체, 변경 있음, 앞선 커밋 있음, 충돌 있음 순으로 필터를 바꿉니다. |
| Space, A | 저장소 하나를 선택하거나 현재 목록에서 변경이나 보낼 커밋이 있는 저장소를 모두 선택·해제합니다. |
| S, U | 파일 행에서는 한 파일의 스테이징·해제를 검토합니다. 저장소 행에서는 선택한 저장소들에 적용하며, 선택이 없으면 현재 저장소를 씁니다. |
| C, M | 공통 커밋 메시지를 입력합니다. 검토 화면에서 M으로 한 저장소의 메시지를 고칩니다. Ctrl+U는 입력을 지웁니다. |
| P | 보낼 커밋과 대상 업스트림 브랜치를 검토합니다. |
| Y, Esc | 검토 화면에서 준비된 작업을 실행하거나 취소합니다. 목록에서 Esc를 누르면 Git 화면을 닫습니다. |

파일 앞 두 칸은 차례로 인덱스와 작업 트리의 상태입니다. 점은 변경 없음,
`??`는 미추적 파일, `MM`은 스테이징 뒤 추가로 수정한 파일입니다.
파일을 선택하면 스테이징한 부분과 추가 수정 부분의 diff를 따로 볼 수 있습니다.
저장소 행의 마지막 숫자는 변경된 경로 수입니다. 초록색과 빨간색 숫자는
HEAD를 기준으로 추적 파일에서 추가·삭제한 줄 수입니다. 첫 커밋 전에는
스테이징한 내용을 집계합니다. ↑와 ↓는 앞서거나 뒤처진 커밋 수입니다.

**작업 시작 시점과 비교하기**
다른 도구에 일을 맡기기 전에 **B**를 누르세요. Jem은 저장소별 HEAD와
그때 이미 수정됐거나 미추적 상태였던 파일의 디스크 내용을 메모리에 보관합니다.
**V**로 읽기 전용 비교 화면과 일반 상태 화면을 오가고, **Shift+B**로
기준점을 지웁니다. 비교 화면은 작성자와 관계없이 기준점 이후의 최종 차이를
보여줍니다. 도중에 커밋한 변경도 포함합니다. 스테이징만 하거나 편집 내용을
아직 저장하지 않았다면 파일 내용의 차이는 생기지 않습니다. 기준점은 종료할 때
사라집니다. 파일당 8 MiB, 전체 32 MiB까지 보관하며 변경된 중첩 작업 트리가
있으면 기준점을 만들지 않습니다.

**커밋과 푸시**
C는 선택한 각 저장소의 인덱스 전체를 커밋합니다. 선택이 없으면 현재 저장소에
적용합니다. 저장소 행에서 S를 실행할 때는 새 파일도 검토하세요. P는 검토한
커밋을 설정된 업스트림 브랜치에 강제 옵션 없이 푸시합니다. 푸시 대상이 하나이고
보낼 커밋이 있으며 받을 커밋이 없는 경우에만 실행합니다. 충돌, 분리된 HEAD,
업스트림 누락이나 브랜치 분기는 터미널에서 해결하세요. Git이 터미널에서
인증 정보를 묻지 않으므로 미리 인증을 설정해야 합니다.

Jem은 쓰기 직전에 상태를 다시 확인합니다. 스테이징할 때는 파일 내용,
푸시할 때는 목적지도 재확인합니다. Git 명령이 실행되는 도중에는 다른 프로그램이
변경할 수 있습니다. 여러 저장소는 차례로 처리합니다. 뒤에서 실패해도 앞에서
성공한 작업은 유지됩니다. 결과 화면에서 돌아오면 실패한 저장소만 다시 시도할 수
있습니다. 최대 작업 트리 128개, 경로 16,384개, 상태 데이터 8 MiB를 다룹니다.
Git 명령별 표준 출력은 1 MiB, 미리보기는 4,096줄까지 표시하고 한 줄에서
최대 4,096바이트를 읽습니다.

## 내장 터미널

![Jem에서 두 파일을 열고 아래 터미널에서 hello.jhp를 실행한 화면](examples/terminal.png)

| 키 또는 버튼 | 동작 | Alt+X 명령 |
| --- | --- | --- |
| Ctrl+&#96; 또는 >_ | 최근 편집 버퍼와 터미널 사이 전환. 없으면 새로 열기 | `terminal` |
| Ctrl+Shift+&#96; 또는 Shift를 누르고 >_ 클릭 | 편집기 아래 터미널 패널 표시 또는 숨기기 | `toggle-terminal-panel` |
| Ctrl+Shift+T | 독립된 셸 하나 더 열기 | `new-terminal` |

&#96;는 백틱 키입니다. 입력할 영역을 클릭하거나 Ctrl+&#96;로 포커스를
바꾸세요. 경계선을 드래그하면 높이가 바뀝니다. **Hide**로 숨겨도 프로그램은
계속 실행됩니다. 창이 너무 낮으면 포커스가 있는 버퍼만 잠시 표시합니다.
탭의 초록색 점은 실행 중, 회색 점은 종료를 뜻합니다. 종료 후에도 출력을 읽고
복사할 수 있습니다. **Enter**를 누르면 같은 탭에서 같은 프로그램을 다시 실행합니다.

셸의 시작 디렉터리는 Jem을 실행한 디렉터리입니다. `JEM_SHELL`에는 실행 파일
이름 또는 경로 하나를 지정하세요. 기본값은 `$SHELL`이고 값이 없으면
`/bin/sh`을 사용합니다. 최대 16개 세션을 동시에 실행할 수 있습니다.
각 세션은 `TERM=xterm-256color`인 리눅스 PTY를 사용하고 숨겨진 동안에도
출력을 처리합니다.

* 두 번 클릭하면 단어를, 세 번 클릭하면 자동 줄바꿈된 한 줄 전체를 선택합니다.
  포커스가 있는 터미널의 오른쪽 가장자리로 마우스를 옮겨 스크롤바를 끌 수 있습니다.
* Ctrl+Shift+C/V로 복사하고 붙여넣습니다. Shift+PageUp/PageDown이나 휠로
  스크롤하고 Ctrl+Plus/Minus/0으로 확대, 축소, 초기화합니다. 프로그램이
  마우스를 쓰면 Shift를 누른 채 드래그해 선택하세요. 줄바꿈이 들어 있는
  내용을 붙여넣으면 셸에서 명령이 실행될 수 있습니다.
* Ctrl+Shift+V나 Shift+Insert 직후에 Enter를 눌러도 붙여넣은 텍스트가
  먼저 전달됩니다. 응답을 기다리는 중에 버퍼를 전환하거나 닫기 확인창을
  열면 붙여넣기와 뒤에 대기 중인 입력이 함께 취소됩니다.
* 터미널에서도 Alt+X, Alt+B, 버퍼 순환, 터미널 단축키, Ctrl+Shift+W,
  Ctrl+Q를 쓸 수 있습니다. 텍스트 편집용 바인딩은 편집기에서만 동작하므로
  Ctrl+C, Ctrl+D, Ctrl+W, Ctrl+P, Ctrl+G와 Escape는 프로그램에 전달됩니다.
  터미널에서 쓸 키를 바꾸려면 위 표의 명령이나 `rename-buffer`,
  `save-all-buffers`, `reload-config`에 연결하세요.

## 편집

**Ctrl+V** 직후에 **Ctrl+S**를 눌러도 붙여넣은 내용이 함께 저장됩니다.
찾기나 다른 이름으로 저장할 때 **Enter**를 누르면 붙여넣은 검색어나
경로가 도착한 뒤 처리합니다. 붙여넣을 수 없다는 안내가 나오면 **Ctrl+U**로
입력란을 비우고 다시 시도하세요. 다른 버퍼로 옮기거나 포커스를 잃거나
**Escape**를 누르면 대기 중인 붙여넣기와 뒤이은 편집이 함께 취소됩니다.
클립보드 응답은 최대 5초 동안 기다립니다.

| 키 | 동작 |
| --- | --- |
| Ctrl+S, Ctrl+Shift+S | 현재 파일 저장, 새 경로에 저장 |
| Alt+X, Ctrl+P 또는 Commands 클릭 | 이름 앞부분으로 명령 찾기. 방향키, Tab, Enter 사용 |
| Ctrl+F | 입력한 문자열 찾기. Enter로 다음 항목, Shift+Enter로 이전 항목 찾기 |
| Alt+F | 열린 텍스트 버퍼와 저장하지 않은 메모에서 본문 찾기 |
| F3, Shift+F3 | 현재 버퍼의 마지막 검색어로 다음 또는 이전 항목 찾기 |
| Ctrl+H, Ctrl+Shift+H | 현재 텍스트 버퍼에서 한 곳만 바꾸거나 모두 바꾸기 |
| 방향키, Home, End, Page Up/Down | 이동. Shift로 선택. Ctrl+Home/End는 문서 처음과 끝으로 이동 |
| Ctrl+←/→, Ctrl+Shift+←/→ | 단어 단위로 이동하거나 선택 영역 늘리기 |
| Ctrl+Backspace, Ctrl+Delete | 선택한 부분 또는 왼쪽이나 오른쪽 단어 지우기 |
| Ctrl+A, Ctrl+C/X/V | 전체 선택, 복사, 잘라내기, 붙여넣기 |
| Tab, Shift+Tab | 선택한 줄 들여쓰기, 선택한 줄이나 현재 줄 내어쓰기 |
| Ctrl+Z, Ctrl+Shift+Z 또는 Ctrl+Y | 실행 취소, 다시 실행 |
| Ctrl+D, Ctrl+U, Ctrl+Shift+C | 선택 영역 또는 현재 줄 복제, 대문자 변환, 주석 처리 |
| Ctrl+Enter, F5 | 선택 영역 또는 현재 줄 실행, 설정과 테마 다시 읽기 |
| Enter, Shift+Enter | Jihoop 코드 들여쓰기와 함께 줄바꿈, 들여쓰기 없이 줄바꿈 |
| F12, Ctrl+F12 | [심벌 정의로 이동, 타입 정의로 이동](#jihoop-언어-서버) |
| Shift+F12 | [검사한 파일에서 참조 찾기](#jihoop-언어-서버) |
| Alt+I / Alt+O | [호출하는 함수와 호출되는 함수 찾기](#jihoop-언어-서버) |
| F2 | [열려 있는 파일에서 심벌 이름 변경 검토 및 적용](#jihoop-언어-서버) |
| Ctrl+Shift+O | [현재 파일의 심벌로 이동](#jihoop-언어-서버) |
| Ctrl+T | [열어 둔 Jihoop 파일에서 선언 찾기](#jihoop-언어-서버) |
| Ctrl+E, Ctrl+Shift+E | [선택 영역 확대, 한 단계 축소](#jihoop-언어-서버) |
| Ctrl+Shift+F | [선택한 줄이나 Jihoop 버퍼 전체의 서식 정리](#jihoop-언어-서버) |
| `Ctrl+[`, `Ctrl+]` | [코드 영역 접기, 펼치기](#코드-접기) |
| `Ctrl+Shift+[`, `Ctrl+Shift+]` | 모든 영역 접기, 펼치기 |
| Alt+Left, Alt+Right | [코드 이동 기록에서 뒤로 가기, 앞으로 가기](#jihoop-언어-서버) |
| F1, Ctrl+Space | [이름 설명 보기, 심벌 자동 완성](#jihoop-언어-서버) |
| Ctrl+Shift+Space | [함수 호출에서 현재 매개변수 보기](#jihoop-언어-서버) |
| Ctrl+. | [Jihoop 파일의 첫 오류에 대한 빠른 수정 미리 보기](#빠른-수정-체험하기) |
| Ctrl+G, Escape | 실행 중인 확장 중단, 입력창 닫기 또는 선택 해제 |

`let 이름_2 = 42`의 맨 앞에서 **Ctrl+→**를 두 번 누른 뒤 **Ctrl+Shift+←**를
누르면 `이름_2`가 선택됩니다. 단어 단위로 이동하거나 지울 때는 바로 옆의
공백을 건너뛰고 이름이나 연속된 문장 부호의 경계에서 멈춥니다. CRLF도
줄바꿈 하나로 처리합니다. **Ctrl+Z**를 한 번 누르면 지운 단어가 복원됩니다.

여러 줄을 선택하고 **Tab**을 누르면 각 줄 앞에 공백 네 칸이 붙습니다.
탭으로 시작하는 줄에는 탭 하나를 더 붙입니다. 빈 줄과 선택이 끝나는
지점이 줄 맨 앞인 마지막 줄은 그대로 둡니다. **Shift+Tab**은 첫 탭
위치까지 최대 네 칸을 지웁니다. **Ctrl+Z**로 한 번에 되돌릴 수 있습니다.

선택 영역이 없으면 **Tab**은 커서에 탭 문자를 넣습니다. 현재 줄 전체를
옮기려면 **Alt+X**에서 `indent-lines` 또는 `unindent-lines`를 실행하세요.

찾기나 바꾸기 입력란에 글자를 입력하는 동안 일치하는 부분이 강조됩니다.
**Escape**를 누르면 미리 보기가 닫히고 원래 선택 영역으로 돌아갑니다.

**Ctrl+F**를 누르고 `한글`을 입력한 다음 **Enter**를 누르세요. **F3**로 다음
항목을, **Shift+F3**로 이전 항목을 선택합니다. 양방향 모두 한 번씩 순환합니다.
검색할 때 대소문자를 구분하며, 이어진 이모지처럼 한 글자로 표시되는 문자는
통째로 선택합니다. 예를 들어 `👩`를 검색하면 `👩‍⚕️`는 건너뜁니다. `👩‍⚕️` 뒤에서
**Backspace**를 한 번 누르면 이모지 전체가 지워집니다.
**Alt+X**에서 `find`, `find-next`, `find-previous`를 찾을 수 있습니다.

한 음절을 이루는 자모는 함께 움직이고 지워집니다. 예를 들어 자모 세 개로
쓴 `한`은 **Backspace** 한 번에 지워집니다. `Aᆨ`에서는 홀로 남은 종성만
지워지고 `A`는 그대로 남습니다. 원래 바이트를 유지하므로 완성형 `한`을
검색하면 자모 세 개로 쓴 음절은 건너뜁니다.

한 곳만 바꾸려면 **Ctrl+H**(`replace`)를 누르고 `한글`을 입력한 뒤 **Enter**를
누르세요. 이미 선택한 부분이 검색어와 같으면 그 위치에서 시작합니다.
**F3**나 **Shift+F3**로 다른 항목을 고를 수 있습니다. **With**에 `문자`를
입력하고 **Enter**를 누르면 해당 항목이 바뀝니다. 빈칸으로 두고 **Enter**를
누르면 해당 항목이 삭제됩니다. **Escape**나 **Ctrl+G**로 취소하면 원래 선택
영역이 복원됩니다.

**Ctrl+Shift+H**(`replace-all`)는 버퍼 처음부터 겹치지 않는 항목의 수를
미리 보여 줍니다. **All with**에 새 문자열을 입력하고 **Enter**를 누르면
바꾼 개수가 표시되고 커서는 마지막 변경 직후에 놓입니다. **Ctrl+Z**로 한 번에
실행 취소하고 **Ctrl+S**로 따로 저장할 수 있습니다. 결과가 8 MiB를 넘으면
버퍼를 변경하지 않습니다.

검색어와 바꿀 문자열은 각각 UTF-8 기준 4,095바이트까지 입력할 수 있습니다.
**Ctrl+U**로 입력을 지우고 **Ctrl+V**로 여러 줄을 붙여넣을 수 있습니다.
입력창에서 줄바꿈은 `\n`이나 `\r\n`으로 표시됩니다. 이 기호를 직접 입력하면
역슬래시까지 포함한 문자열을 찾습니다.

여러 줄을 마지막 줄바꿈까지 선택해 보세요. **Ctrl+D**는 빈 줄을 추가하지
않고 선택한 줄을 복제합니다. **Ctrl+Shift+C**는 선택한 줄만 주석으로
바꿉니다. **Alt+X**에서 `sort-lines`를 실행하면 각 줄의 LF와 CRLF는
그 자리에 두고 내용만 정렬합니다.

단어를 더블 클릭하거나 줄을 세 번 클릭해 선택하세요. 줄을 선택하면
줄바꿈도 포함됩니다. 마지막 클릭에서 버튼을 누른 채 드래그하면 단어나
줄 단위로 선택 영역을 늘릴 수 있습니다. 휠로 스크롤하세요.

한글 조합 중인 글자는 실행 취소 기록에 남지 않습니다. 한글, 결합 문자,
이어진 이모지의 경계는 tui를 따릅니다. 글꼴과 복잡한 문자 조판은 gui의 지원 범위를
따릅니다. Jihoop(`.jhp`) 구문 강조는 편집기에 내장되어 있습니다. 반복문의
`for`와 `in`, 증명에 쓰이는 `def`, `theorem`, `by`, 계약을 나타내는 `requires`와
`ensures`도 강조합니다. Markdown은 함께 설치되는 확장이 강조합니다. 그 밖의
텍스트 파일은 강조 확장을 추가하기 전까지 일반 텍스트로 엽니다.

중첩 블록 주석과 백틱으로 감싼 여러 줄 문자열은 스크롤하거나 편집해도
범위에 맞춰 강조합니다. [snippet.jhp](examples/snippet.jhp)에서 `total`을
정의하는 줄은 6행입니다. [강조된 예시](examples/multiline.png)에서
3행의 주석 처리한 초안과 9행의 문자열을 비교해 보세요.

`.jhp` 파일에서 `fn demo() {}`의 중괄호 사이에 커서를 놓고 **Enter**를
누르세요. 닫는 괄호가 다음 줄로 옮겨지고 들여쓴 가운데 줄에 커서가
놓입니다. `()`와 `[]`에서도 쓸 수 있습니다. **Ctrl+Z**로 한 번에 되돌리거나
**Shift+Enter**로 들여쓰기 없이 줄만 바꿀 수 있습니다.

NUL이 없는 8 MiB 이하의 일반 UTF-8 파일을 엽니다. 커서를 옮기거나 글자를
선택하고 지울 때 CRLF를 줄바꿈 하나로 처리합니다. Enter는 현재 줄의 줄바꿈
방식을 따르고 마지막 줄에서는 앞줄의 방식을 따릅니다. 줄바꿈을 모두 지워도
원본 파일의 첫 줄바꿈 방식을 기억합니다. 새 파일은 LF로 시작합니다.
붙여 넣은 내용은 바이트 그대로 유지합니다.

경로는 최대 4,095바이트까지 쓸 수 있으며 파일 시스템의 제한도 적용됩니다.
임시 파일에는 짧은 이름을 따로 씁니다. 파일명이 255바이트까지 허용되는
파일 시스템에서는 한글 85자로 된 이름도 저장할 수 있습니다.

파일 열기와 저장은 동기식입니다. 저장 전 디스크와 원본을 비교한 뒤
같은 디렉터리의 임시 파일로 교체합니다. 기존 파일은 사용자가 소유하고
쓸 수 있으며 하드 링크가 하나여야 합니다. 심볼릭 링크는 거부합니다.
새 경로에는 기존 파일을 덮어쓰지 않습니다. 비교 이후 쓰는 도중에 발생한
외부 변경까지 막지는 못합니다. ACL과 확장 속성은 복사하지 않습니다.
실행 취소 기록은 변경 32,768건 또는 변경 데이터 16 MiB를 넘으면 새로 쌓습니다.

## 명령 만들기

Jem 0.12.0은 0.4.0에서 도입한 타입이 있는 콜백을 그대로 사용합니다.
0.4.0보다 오래된 버전에서 명령을 옮길 때는
`fn(*Context) -> Reply` 타입의 함수로 작성한 뒤 `command(jem, name, callback)`으로
등록하세요. 확장 실행에는 Jihoop main을 사용하세요.

`$XDG_CONFIG_HOME/jem/init.jhp`에 신뢰하는 Jihoop 코드를 저장하고 **F5**를
누르세요. 기본 경로는 `~/.config/jem/init.jhp`입니다. 잠깐 써 볼 코드는
선택한 뒤 **Ctrl+Enter**를 누르세요. 선택 영역이 없으면 현재 줄을 실행합니다.
Jem은 프로젝트 디렉터리의 설정을 자동으로 읽지 않습니다.

Jem이 [확장 API](extensions/api.jhp)를 가져오고 명령과 단축키를 등록할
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

저장소에서 창을 열지 않고 [전체 예제](examples/init.jhp)를 확인하려면
`out/jem --check-config examples/init.jhp`를 실행하세요. 이 명령은 파일의
최상위 코드를 실행해 명령과 단축키 등록을 검사합니다. 평소 쓰는 설정 파일은
읽지 않으며 등록된 명령을 호출하지 않습니다. 사용자 권한으로 실행되므로
신뢰하는 코드만 불러오세요.

Jihoop은 설정을 불러올 때 콜백 코드도 검사합니다. 현재 줄이나 선택 영역이
비어 있을 수 있으므로 첫 바이트를 `c.text[0]`으로 읽기 전에 `c.text.len > 0`인지
확인하세요. 설정을 다시 불러올 때 컴파일이 실패하면 기존 단축키가 유지됩니다.

### 인자와 실행 환경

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
마지막에 연결한 명령을 사용합니다. [기본 명령](extensions/defaults.jhp)을 참고하세요.

### 모드와 연속 단축키, 훅

[글쓰기 예제](examples/writing.jhp)와 [notes.md](examples/notes.md)를 함께 써 보세요.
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

### 직접 만든 모드에서 원문 강조하기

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
[Markdown 강조 확장](extensions/markdown_faces.jhp)에서 볼 수 있습니다.

### 버퍼 전체와 이동 패널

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

### 커서 이동과 범위 편집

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
결과를 폐기합니다. 실제 사용 예는 [Markdown 명령](extensions/outline.jhp)을
참고하세요.

### 단축키 다시 읽기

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

## Jihoop 언어 서버

작업 공간 루트에서 모듈을 가져오는 예제를 열어 보세요.

```sh
jem/out/jem --lsp jem/examples/square.jhp
```

`square`에 커서를 놓으세요. **F1**(`show-hover`)으로 함수 시그니처를 보고
**F12**(`goto-definition`)로 [math.jhp](examples/math.jhp)의 선언에 이동합니다.
**Alt+Left**(`go-back`)로 호출한 곳에 돌아오고 **Alt+Right**(`go-forward`)로
선언을 다시 찾아갈 수 있습니다.

`square`를 어디에서 사용하는지 보려면 이름 위에서 **Shift+F12**(`find-references`)를
누르세요. 서버가 검사한 파일에서 선언 자체를 제외한 사용 위치를 보여 줍니다.
저장하지 않은 버퍼와 가져온 모듈도 검사합니다. 다른 파일의 호출도 찾으려면
해당 파일을 Jem에서 함께 여세요.

각 행에 경로와 1부터 시작하는 줄 번호, UTF-8 바이트 기준 열 번호가 표시됩니다.
`square.jhp:3:`처럼 경로나 위치의 일부를 입력해 목록을 좁히세요.
대소문자를 구분하며 **Ctrl+U**로 필터를 지울 수 있습니다. ↑와 ↓,
Page Up과 Page Down, Home과 End로 고른 다음 Enter를 누르거나 원하는 행을
클릭하세요. Escape로 이동을 취소할 수 있습니다.

Jihoop은 참조 목록을 나누어 보냅니다. Jem은 참조를 최대 32,768개까지
셉니다. 마지막 응답을 받은 뒤에 목록을 표시하며 요청이 실패하면 그때까지
받은 결과를 버립니다. 이전 버전의 서버가 한 번에 보낸 응답이 너무 커서
읽을 수 없다면 **F1**으로 다시 연결하세요.

목록에는 앞에서부터 최대 128개 위치를 담으며 경로와 표시 문구의 합계는
60,000바이트까지입니다. 결과가 더 있으면 하단에 표시합니다. 필터는 목록에
담긴 항목에서만 찾습니다.

[checkout.jhp](examples/checkout.jhp)의 `checkout` 위에서 **Alt+O**(`find-callees`)를
누르세요. `subtotal`을 두 번 부르므로 두 호출이 각각 표시됩니다. `dis`를 입력하고
**Enter**로 `discount` 정의로 이동하세요. 여기서 **Alt+I**(`find-callers`)를 누르고
**Shift+Enter**로 9행의 호출로 돌아갈 수 있습니다. [호출 목록](examples/call-hierarchy.png)은
열어 둔 버퍼와 Jihoop이 검사한 의존 파일을 대상으로 합니다. 다른 파일에서 부르는
곳도 찾으려면 그 파일을 여세요.

`square.jhp`와 `math.jhp`를 함께 여세요. `square` 위에서 **F2**(`rename-symbol`)를
누르고 `area`를 입력한 다음 **Enter**로 미리 보세요. ↑와 ↓ 또는 마우스 휠로
선언, 가져오기 구문, 호출을 살펴볼 수 있습니다. 다시 **Enter**를 누르면 모두
바뀌고 **Esc**로 취소할 수 있습니다. 파일은 자동으로 저장되지 않습니다.
두 탭 모두에서 마지막 편집이 이름 변경이라면 어느 탭에서든 **Ctrl+Z**로 함께
되돌리고 **Ctrl+Y**로 다시 적용합니다. 다른 탭에서 추가로 편집했거나 탭을
닫았다면 현재 버퍼만 바뀌고 안내가 표시됩니다.

이름을 바꿀 선언과 호출이 있는 파일을 먼저 여세요. 서버가 열린 파일을 기준으로
새 이름을 검사합니다. 이름 충돌이나 컴파일 오류가 있거나 닫힌 파일까지 고쳐야
하면 서버가 변경을 거절할 수 있습니다. 공개 API를 바꿀 때는 다른 프로젝트도
별도로 확인하세요. 이 기능은 `prepareRename`과 버전이 지정된 편집을 지원하는
언어 서버가 필요하며 안전 모드에서는 쓸 수 없습니다.

`square(4)`에서 `4` 바로 앞에 커서를 놓고 **Ctrl+Shift+Space**(`show-signature`)를
누르세요. 하단에 함수 시그니처가 나타나고 현재 매개변수인 `x: i64`가 강조됩니다.
아직 호출을 다 입력하지 않았을 때도 쓸 수 있습니다. 제네릭 함수 호출에서
추론된 시그니처가 여러 개라면 같은 단축키를 다시 눌러 차례로 확인하세요.
Escape를 누르거나 커서를 옮기면 안내가 사라집니다.

같은 자리에서 **Ctrl+E**(`expand-selection`)를 세 번 눌러 보세요.
`4`, `(4)`, `square(4)` 순서로 선택 영역이 넓어집니다.
**Ctrl+Shift+E**(`shrink-selection`)로 한 단계씩 줄이면 처음 커서 위치나
선택 영역으로 돌아갑니다. 오른쪽에서 왼쪽으로 선택한 상태에서도 쓸 수 있습니다.
Jem은 백그라운드에서 한 번 요청해 최대 48단계를 기억합니다. 커서를 옮기거나
탭을 바꾸거나 열려 있는 `.jhp` 파일을 수정하면 이 기록을 지웁니다.

언어 서버가 `selectionRangeProvider`를 지원하지 않으면 안내 문구가 나타나고
선택 영역은 그대로 유지됩니다.

`.jhp` 파일에서 **Ctrl+Shift+F**(`format-source`)를 누르면 현재 버퍼의
서식을 정리합니다. 파일은 저장하지 않습니다. 선택 영역이 있으면 그 영역에
걸친 줄만 정리합니다. 다음 줄 맨 앞까지 선택했다면 그 줄은 제외합니다.
**Ctrl+Z**를 한 번 누르면 원래 내용과 선택 영역이 함께 돌아옵니다.

언어 서버가 `textDocument/rangeFormatting`을 지원하면 선택 영역의 서식을
요청합니다. 파일 전체만 처리하는 서버라면 응답을 원래 줄과 대조한 뒤
선택한 줄만 반영합니다. 정리한 줄의 줄바꿈은 LF로 바뀔 수 있습니다.
응답을 기다리는 동안 커서를 옮기거나 버퍼를 바꾸거나 내용을 수정하면
응답을 적용하지 않습니다.

[outline.jhp](examples/outline.jhp)를 열고 **Ctrl+Shift+O**(`goto-symbol`)를
누르세요. **Symbols** 목록에는 저장하지 않은 변경 사항까지 반영해 서버가
검사한 현재 파일의 선언이 소스 순서대로 나타납니다. 이름(`거리`)이나
종류(`function`), 위치(3번째 줄은 `:3:`)로 목록을 좁힐 수 있습니다.
Enter를 누르거나 행을 클릭하면 해당 이름으로 이동합니다. **Alt+Left**로
돌아오세요. 필터와 페이지 이동, 취소 방법은 **References**와 같습니다.

필드와 열거형 멤버, 지역 변수는 목록에 없습니다. 스크립트에서 선언한
지역 변수도 빠집니다.
Jihoop은 한 파일에서 심벌을 최대 8,192개까지 보내며 응답 크기는
약 8 MiB까지입니다. 받은 행 전체에서 검색할 수 있습니다. **Server limit**이
표시되면 서버가 보내지 못한 선언이 더 있을 수 있습니다.

열려 있는 모든 `.jhp` 파일에서 찾으려면 **Ctrl+T**(`goto-workspace-symbol`)를
누르세요. `math.jhp`와 `square.jhp`를 열어 놓고 `math square`를 입력하면
함수가 선언된 파일을 찾을 수 있습니다. 목록이 나타나기 전부터 입력해도 됩니다.
각 단어는 이름, 종류, 경로, 위치 중 어느 곳과 일치해도 됩니다. 대소문자를
구분하지 않고 유니코드 조합 방식이 다른 같은 글자도 찾습니다.
**Enter**로 이동하고 **Alt+Left**로 돌아오세요. **Esc**로 취소합니다.

전체 목록에도 같은 개수와 용량 제한이 적용됩니다. **Server limit**이 보이면
이름의 일부를 입력하고 **Ctrl+Enter**로 서버에 직접 검색을 요청하세요.
**Ctrl+U**로 처음 목록을 다시 봅니다. 안전 모드에서는 언어 서버를 사용할 수
없습니다. 터미널에서는 Ctrl+T가 실행 중인 프로그램에 전달됩니다.

[points.jhp](examples/points.jhp)를 열고 `println(point.x)`의 `point`에
커서를 놓으세요. **F12**를 누르면 `let point`로 이동합니다. 같은 위치에서
**Ctrl+F12**(`goto-type-definition`)를 누르면 `struct Point`로 이동합니다.
추론된 구조체나 열거형이 아직 저장하지 않은 모듈에 정의되어 있어도
찾아갑니다. `i64` 같은 내장 타입에는 이동할 선언이 없습니다.

**Ctrl+F12**를 사용하려면 Jihoop 언어 서버가 `typeDefinitionProvider`를
지원해야 합니다. Jem을 시작하기 전에 `JIHOOP`을 Jihoop main의
실행 파일 경로로 설정하세요. 이 기능이 없는 서버에서는 안내 문구가 나타나고
커서는 그대로 유지됩니다. **F12**는 계속 쓸 수 있습니다.

`Point { x }`의 `x`에서 **F12**를 누르면 지역 변수와 필드 선언 중 하나를
고를 수 있습니다. **Go to** 목록에는 파일 이름과 1부터 세는 줄 번호,
UTF-8 바이트 기준 열 번호가 표시됩니다. 파일 이름을 입력해 목록을 좁히거나
↑와 ↓로 후보를 고른 뒤 Enter를 누르세요. 원하는 행을 클릭해도 됩니다.
Escape를 누르면 이동을 취소합니다.

Jem은 같은 파일 안에서 이동하거나 **Go to**, **References**, **Symbols**에서 고른 경우를
포함해 최근 64번의 이동을 기억합니다. 뒤로 간 다음 다른 위치로 이동하면
앞으로 가기 기록이 새 경로로 바뀝니다. 커서를 옮기거나 탭을 바꾸거나
조회를 취소하면 기록은 그대로 남습니다. 닫은 버퍼는 같은 경로를 다시
열어도 건너뜁니다.

내용이 그대로라면 뒤로 갈 때 커서와 선택 영역도 복원됩니다. 내용을 고쳤다면
실행 취소 기록을 따라 원래 텍스트의 현재 위치로 이동하고 선택을 해제합니다.
해당 기록이 사라진 경우에는 원래 줄과 화면상 열에 가장 가까운 위치로 이동합니다.

새 줄에 `pri`를 입력한 뒤 **Ctrl+Space**(`complete-symbol`)를 누르세요.
이어서 글자를 입력하거나 방향키로 후보를 골라 Enter로 확정하고
Escape로 취소할 수 있습니다. **Ctrl+Z**로 자동 완성을 되돌립니다.
이미 입력된 이름과 같은 후보를 고르면 커서만 이름 끝으로 이동하고
실행 취소와 다시 실행 기록은 그대로 남습니다.
이 명령들은 Alt+X에서도 실행할 수 있습니다.

`--lsp`로 시작하거나 언어 명령을 처음 실행하면 실시간 진단이 켜집니다.
Jem은 첫 오류에 밑줄을 긋고 하단에 설명을 표시합니다.
[클라이언트](src/lsp.jhp)는 열린 `.jhp` 버퍼를 로컬 `jihoop lsp` 프로세스
하나로 보냅니다. 잠시 입력을 멈추면 저장하지 않은 의존 파일의 변경까지
백그라운드에서 검사합니다. 프로그램 본문은 실행하지 않습니다.
안전 모드에서는 이 기능이 꺼집니다. 실행에 실패하면 `JIHOOP`을 확인한 뒤
F1으로 다시 시도하세요.

최대 128개 파일, 합계 32 MiB까지 동기화합니다. 처음 검사한 뒤에는 바뀐 파일의
내용만 보냅니다. 요청당 제한 시간은 20초입니다. 파일이 바뀌면 이전 결과를 버리고
커서를 옮기거나 버퍼를 전환하면 대기 중인 정의 이동, 자동 완성, 빠른 수정을
취소합니다.

### 코드 접기

Jem 디렉터리에서 `jem --lsp examples/folding.jhp`를 실행하세요. 3번 줄과
8번 줄 옆의 화살표를 누르면 필드 목록과 보조 함수 본문이 접힙니다. 줄 번호는
원본과 같습니다. **Ctrl+F**로 `peak`를 찾으면 필드 목록은 접어 둔 채
보조 함수가 열리고 검색 결과로 이동합니다.

![두 영역을 접고 기온을 출력하는 반복문을 확인하는 화면](examples/folding.png)

블록 안에서 `Ctrl+[`(`fold-region`)를 누르면 해당 블록이 접힙니다. 한 번 더
누르면 바깥 블록도 접힙니다. 접힌 줄에서 `Ctrl+]`(`unfold-region`)로
다시 펼치세요. `Ctrl+Shift+[`(`fold-all`)와 `Ctrl+Shift+]`(`unfold-all`)는
현재 버퍼의 모든 영역을 접거나 펼칩니다. 본문과 실행 취소 기록은 바뀌지
않습니다. Jem은 Jihoop 언어 서버가 보내는 영역을 최대 8,192개까지 표시합니다.

### 빠른 수정 체험하기

`jem --lsp first.jhp`로 새 파일을 여세요. 아래 예제처럼 두 번째 줄에
`=`를 하나만 입력해 보세요. 값을 비교할 때 왜 `==`가 필요한지 알 수 있습니다.

```jihoop
let answer = 42
if answer = 42 {
    println("Correct!")
}
```

**Ctrl+.**(Ctrl과 마침표)를 누르거나 **Alt+X**에서 `quick-fix`를 실행하세요.
커서 위치와 관계없이 밑줄이 그어진 첫 오류에 대한 제안을 보여 줍니다.
**Why**에서 이유를 읽고 **Before**와 **After**를 비교하세요.
**Enter**로 적용하거나 **Esc**로 취소할 수 있습니다. **Ctrl+Z**는 변경을
되돌립니다. 저장하려면 **Ctrl+S**를 누르세요.

![Jem이 비교 연산자를 설명하고 =를 ==로 바꾸는 모습을 보여 주는 화면](examples/quick-fix.png)

미리 보기에는 실제로 바뀔 줄 번호가 표시됩니다. 예를 들어 값을 바꿀 수 없는
변수에 대입했다면 앞에서 `let`으로 선언한 줄을 고칠 수 있습니다.

슬라이스 타입을 추가해 보려면 새 파일 `tail.jhp`에 두 줄을 입력하세요.

```jihoop
fn tail(xs) = xs[1..]
println(tail([1, 2]))
```

**Ctrl+.** 키를 누르면 호출한 쪽의 배열을 빌리도록 매개변수를 `xs: []i64`로
바꾸는 제안이 나옵니다. Jihoop은 이 변경이 모든 호출에 맞는지 먼저 검사합니다.
증명에서는 목표와 일치하는 보조 정리가 있으면 `by ?`를 `by { exact? }`로
바꾸는 제안을 받을 수 있습니다.

새 파일 `scores.jhp`에 `println(sum([14, 28]))`을 입력해 보세요.
**Ctrl+.** 키를 누르고 **Add**에서 추가할 내용을 확인하세요.
**Enter**를 누르면 맨 위에 `import std.slice { sum }`이 들어갑니다.
**Ctrl+S**로 저장한 뒤 터미널에서 `jihoop run scores.jhp`를 실행하면
`42`가 출력됩니다.

현재 `.jhp` 파일에서 짧은 부분 하나를 바꾸거나 표준 라이브러리의 필요한
이름을 가져오는 한 줄을 추가할 수 있습니다. 명령 실행, 다른 파일의 편집,
여러 곳을 한꺼번에 바꾸는 제안은 무시합니다. 빠른 수정은 프로그램을 실행하거나
파일을 저장하지 않습니다.

## 응답성과 LSP 입력

```sh
jem/out/jem --lsp-stream capture.bin app.jhp
jem/out/jem --lsp-stream - app.jhp < capture.bin
```

서버에서 클라이언트로 보내는 JSON-RPC 프레임을 입력합니다. 헤더는 CRLF,
Content-Length는 UTF-8 바이트 단위입니다. 하단에 메시지 수와 전체 URI 중
마지막 textDocument/publishDiagnostics 목록의 크기가 표시됩니다.
별도 옵션인 `--lsp-stream`은 수신 스트림을 관찰하고 잘못된 JSON을 집계합니다. 프레임 오류나
4 KiB 초과 헤더, 8 MiB 초과 본문은 읽기를 중단합니다. 중첩 깊이는 64까지이며
메서드와 필드 이름은 이스케이프 없이 작성된 경우를 인식합니다.

- UI 스레드가 창, 버퍼별 편집 상태와 PTY 입출력을 관리합니다.
- 네이티브 읽기 스레드가 프레임과 JSON을 처리합니다. UI는 원자적으로 공개된
  집계를 초당 최대 10번 읽습니다. 알림마다 UI 작업을 쌓지 않습니다.
- 별도 스레드가 확장 프로세스와 파이프로 통신합니다. Jihoop 소스는 익명
  파일을 표준 입력으로 전달합니다. 명령은 크기가 제한된 사본을 받습니다.
  현재 버퍼, 문서 버전, 커서 또는 선택이 달라지면 늦게 도착한 편집이나
  터미널 실행 요청을 버립니다. 컴파일에 실패하거나 명령이 느려져도 편집을
  계속할 수 있습니다.

## 검증

`jihoop test --offline modes panels extensions faces`로 설정과 확장을 확인합니다.
전용 jway 화면에서는 `jihoop test --offline outline_ui faces_ui`로 목차와 원문 강조를 확인하세요.

`jihoop test --offline markdown buffers/zoom explorer/fullscreen`으로 미리보기
배치와 선택, 이동을 확인합니다. 전용 jway 화면에서
`jihoop test --offline markdown_ui explorer_ui/preview`를 실행하면 Ctrl+휠 확대·축소,
전체화면 전환과 클립보드 복사를 확인할 수 있습니다.

파일 트리는 `jihoop test explorer`로 확인합니다. 비공개 jway 화면에서 `jihoop test explorer_ui/project`로 폴더 탐색과 터미널, 크기 조절을 확인하세요.

[tests/main.jhp](tests/main.jhp)에 기본 테스트가, [tests/optional.jhp](tests/optional.jhp)에
선택 테스트가 있습니다. `jihoop test --groups`로 그룹을 보고 `jihoop test --show input/config`로
설정 검사 코드를 확인하세요. [ci.jhp](ci.jhp)의 `jihoop ci`는 기본 테스트와
두 최적화 단계의 버퍼·작업 스레드 테스트, 언어 서버 및 두 Linux 대상의
빌드 검사를 실행합니다. 화면 검사는 해당 그룹을 직접 선택하세요.

`jihoop test lsp extensions/quickfix`로 모듈 사이의 이동, 오래된 응답 무시,
매개변수 안내, 자동 완성과 빠른 수정의 안전성을 검사하세요.
`jihoop test lsp/type_definition`은 타입 정의로 이동하거나 구버전 서버에서
안내 문구를 표시하는지 검사합니다. `jihoop test lsp/navigation lsp/closed_locations lsp/navigation_limit`으로
내용을 고치거나 버퍼를 닫은 뒤에도 뒤로 가기와 앞으로 가기가 작동하는지 확인하세요.
`jihoop test lsp/references lsp/single_reference lsp/reference_limit lsp/large_references`로
저장하지 않은 파일의 참조, 필터, 결과 제한과 오류 복구를 검사합니다.
`jihoop test lsp/reference_progress`는 로컬 테스트 서버로 나누어 받은 응답과
그사이에 도착한 진단, 오류 처리를 검사합니다.
`jihoop test lsp/symbols lsp/symbol_changes lsp/symbol_replies lsp/large_symbols`로
심벌 목록과 버퍼 변경, 잘못된 응답, 서버의 심벌 개수 제한을 확인합니다.
`jihoop test workspace_symbols/navigation workspace_symbols/limit lsp_ui/workspace_symbols`로
여러 파일의 선언 검색과 제한을 넘긴 이름 검색, 비공개 화면 동작을 검사합니다.
`jihoop test folds lsp/folding lsp/folding_limit lsp/folding_changes lsp/folding_replies`로
코드 접기를 확인하세요. `jihoop test lsp_ui/folding`은 전용 창에서 단축키와
줄 번호 옆 화살표, 검색을 확인합니다.
`jihoop test lsp/selection lsp/selection_changes lsp/selection_replies`로
선택 방향과 유니코드 문자 경계를 확인하고 오래된 응답을 무시하는지 검사합니다.
`jihoop test rename/workspace rename/shorthand rename/replies rename/stale`로
여러 파일의 실행 취소, 필드 축약 구문, 잘못된 응답과 버퍼 변경을 확인합니다.
jway와 Vulkan이 있다면 `jihoop test lsp_ui`로 비공개 화면에서 밑줄,
F12, Ctrl+F12, Shift+F12, F2 이름 변경, Ctrl+Shift+O 이동, 뒤로 가기와 앞으로 가기, 정의 선택 목록,
선택 영역 확장과 축소, 매개변수 안내, 자동 완성과 두 가지 빠른 수정 미리 보기를
확인할 수 있습니다.

`jihoop test input/version compile/linux`는 창을 열지 않고 버전을 확인하고
두 Linux 아키텍처용 실행 파일을 빌드해 CPU와 코드 영역을 검사합니다.

`jihoop test git`은 임시 작업 트리, 기준점 비교, 검토 뒤 바뀐 상태와 로컬
bare 저장소로의 푸시를 검사합니다. 선택 검사 `jihoop test git_ui`는
workspace 검사와 같은 비공개 jway 화면에서 키보드와 마우스, 한글 커밋
메시지, 자동 갱신과 응답이 느린 Git 프로세스를 확인합니다.

이 디렉터리에서 `jihoop test --list`로 목록을 보고 `jihoop test --show workers/large`로
개별 검사를 확인하세요. `jihoop test editor/search extensions/live`는 편집과 설정 변경을,
`jihoop test workers/flood workers/large`는 25,001개 알림과 진단 5만 개가 담긴
단일 응답을 검사합니다. `jihoop test display/highlight display/edit display/scratch display/live stress/responsive`는
형제 jway 및 jterm 저장소와 Vulkan이 필요합니다. 비공개 Wayland 화면에서
확장 명령이 대기하고 알림이 들어오는 동안 저장한 바이트와 커서 위치를 확인합니다.

`jihoop test buffers/word_motion buffers/word_delete`로 단어 선택과 실행 취소를
확인하세요. `jihoop test display/words`는 안전 모드에서 복사와 저장을 검사합니다.

`jihoop test editor/reverse_search editor/replace_all editor/replace_limit`로
정확한 문자열 검색과 대용량 편집을 확인하세요.
`jihoop test buffers/find buffers/replace buffers/replace_batch buffers/replace_cancel`은
입력창과 취소 동작을 검사합니다. `jihoop test display/replace`는 비공개 화면에서
한글 입력과 CRLF 유지, 실행 취소 후 저장까지 검사합니다.

`jihoop test open_search`로 탭 간 검색과 긴 줄의 경계, 검색 취소를 확인합니다.
`jihoop test display/open_search`는 한글을 조합해 저장하지 않은 줄을 찾고
마우스로 선택한 뒤 편집·저장하고 파일 내용을 대조합니다.

`jihoop test buffers/images buffers/viewport`로 읽기 전용 이미지 탭과 배율을
검사합니다. `jihoop test workspace/images workspace/inline`으로 전용 화면에서
투명도, GIF 재생, 이미지 아래 터미널의 출력을 확인하세요.

`jihoop test editor/crlf buffers/crlf extensions/crlf extensions/lines lsp/crlf`로 편집,
확장 명령과 정의 이동에서 줄바꿈 처리를 검사하세요.
`jihoop test display/crlf`는 비공개 화면에서 클립보드 내용과 저장한
파일의 바이트까지 확인합니다.

`jihoop test buffers extensions/buffers extensions/terminal`은 버퍼 수명과
확장 응답을 검사합니다. 선택 검사 `workspace`는 이웃한 jterm의 테스트
도구와 비공개 jway 화면을 사용합니다. 예제는
`jihoop test workspace/files workspace/panel workspace/example workspace/program`으로,
PTY 입력, 동시 출력, 종료와 셸 오류는
`jihoop test workspace/terminal workspace/sessions workspace/limit workspace/unavailable`로
확인하세요. `jihoop test workspace/paste_switch workspace/paste_cancel`은
버퍼를 전환하거나 셸 닫기를 취소할 때 붙여넣기와 키 입력 순서를 검사합니다.
`jihoop test workspace/scrollbar`로 포인터가 다른 영역으로 이동할 때
스크롤바가 사라지는지 검사합니다. `jihoop test buffers/identity workspace/picker`로 문서 순서가 바뀌거나
입력이 늦게 도착할 때와 작은 창의 동작을 확인합니다.

`jihoop test workspace/composition`은 편집기, 셸, 버퍼 선택 창을
오갈 때 한글이 한 번씩만 입력되고 조합 중이던 글자는 남지 않는지 확인합니다.
