# 편집기에서 hello.jhp 실행하기

Linux x86-64 또는 AArch64에서 Vulkan 1.1, glibc 2.34 이상과 libxkbcommon을
갖춘 Wayland 세션을 사용합니다.

## Jihoop으로 설치하기

Jem 0.8.0을 설치하거나 빌드하려면 Git과
[Jihoop 0.26.0 이상](https://jihoop-lang.github.io/jihoop/#install)을 `PATH`에 추가하세요.
Git에서 바로 설치하려면 `jihoop install jem` 또는
`jihoop install https://github.com/jihoop-lang/jem.git`을 실행하세요.
로컬에서 작업한 버전을 설치하려면 Jem 저장소에서 다음 명령을 실행합니다.

```sh
jihoop install .
export PATH="$HOME/.local/bin:$PATH"
jem
```

IBM Plex Mono와 IBM Plex Sans, 나눔고딕, 기본 확장이 함께 설치됩니다. 확장과 언어 서버는 Jihoop으로
실행합니다. 둘 다 끄려면 `jem --safe-mode`를 사용하세요. 특정 컴파일러를
사용하려면 `JIHOOP`에 실행 파일 경로를 지정하세요.

`jem --lsp first.jhp`로 [빠른 수정](editing.md#빠른-수정-체험하기)을 체험해 보세요.
오류의 원인을 읽고 제안된 변경을 검토할 수 있습니다.

## 예제 실행

Jem 저장소에서 [예제 설정](@/init.jhp)을 먼저 읽어 보세요. 설정을 검사하면
해당 파일의 Jihoop 코드가 사용자 권한으로 실행됩니다.

```sh
jihoop fetch
jihoop build --offline
out/jem --check-config examples/init.jhp
out/jem examples/init.jhp examples/hello.jhp
```

`init.jhp`에서 **Ctrl+A**와 **Ctrl+Enter**를 차례로 누릅니다. 왼쪽 아래 점이 초록색으로
바뀌면 **Ctrl+Tab**으로 이동한 뒤 **Alt+R**을 누르세요. 소스 아래에 실행
결과가 나타납니다. **Alt+T**로 패널을 숨깁니다.

![hello.jhp 아래에 표시된 터미널 출력](@/terminal.png)

[명령 만들기](extensions.md) · [예제 소스](@/hello.jhp) · [문제 해결](troubleshooting.md)
