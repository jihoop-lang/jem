# Jihoop Script로 Jem 확장하기

![Jem에서 실행 중인 확장 예제](@/jem.png)

## 명령 설정

`$XDG_CONFIG_HOME/jem/init.jhps`에 신뢰하는 코드를 저장하고 F5를 누르세요.
기본 경로는 `~/.config/jem/init.jhps`입니다. 설정과 직접 실행한 코드는
사용자 권한으로 동작합니다. 프로젝트 디렉터리의 설정은 자동으로 읽지 않습니다.

```jhps
command("shout", text => invoke("uppercase", text) + "!")
command("line-number", text => insert(str(context.line)))
command("location", text => message(context.path))
bind("C-b", "shout")
bind("M-t", "toggle-terminal-panel")
bind("M-s", "save-all-buffers")
command("build", text => terminal(["jihoop", "build", "--offline"]))
bind("M-r", "build")
```

## 인자와 실행 환경

콜백은 선택 영역 또는 줄바꿈을 제외한 현재 줄을 받습니다. 문자열을 반환하면
그 범위를 교체합니다. `insert(text)`는 커서에 삽입하거나 선택 영역을 교체하고,
`message(text)`는 안내를 표시합니다. `terminal(argv)`는 새 터미널에서 프로그램을
실행하며 공간이 있으면 아래 패널을 엽니다. 실행 파일과 인자를 NUL이 없는
문자열로 각각 전달하세요. 실행 파일을 포함해 최대 128개이며 셸 확장은
일어나지 않습니다. 신뢰하는 명령만 실행하세요.

`context`에서 경로 `path`, 1부터 시작하는 커서 줄 번호 `line`, 선택 여부
`selected`, 수정 여부 `modified`와 버퍼 고유 번호 `buffer_id`를 읽을 수 있습니다.
표시 이름이나 저장 경로를 바꿔도 번호는 유지됩니다.
`invoke(name, text)`로 Script 명령을 조합할 수 있습니다.
기본 명령과 Script 명령 모두 C-문자, C-S-문자, M-문자에 연결할 수 있습니다.
문자는 영문 소문자를 사용합니다. M-x, C-p, C-g는 예약된 키입니다.
[기본 명령](../../extensions/defaults.jhps)을 참고하세요.

## 단축키 다시 읽기

다시 불러올 때마다 새 VM이 API, 기본 명령, 사용자 설정과 이번에 실행할 영역을
읽습니다. 성공하면 이전 임시 정의와 상태를 교체하고 실패하면 기존 키맵을
유지합니다. F5는 임시 정의를 제거합니다. J는 실행 중 금색, 준비되면 민트색,
VM이 없으면 회색입니다. 한 번에 명령 하나를 처리합니다. 키 연결을 포함해
128개까지 등록할 수 있고 명령 이름은 공백 없는 출력 가능 ASCII 80바이트까지입니다.
설정 파일, 입력, 응답은 각각 64 KiB까지입니다. 3초 초과 또는 취소로 VM이
중단되면 F5로 복구하세요.

## 단축키 확인

메모용 버퍼에서 `hello`를 선택해 Ctrl+B를 누르면 `HELLO!`로 바뀝니다. Ctrl+Z로 되돌리세요. 버퍼에서 임시로 실행한 예제는 F5로 해제합니다.
