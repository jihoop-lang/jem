# 편집기에서 hello.jhp 실행하기

리눅스에서 Vulkan 1.1, glibc 2.34 이상과 libxkbcommon이 있는 Wayland 세션을 사용합니다.

## jpm으로 설치하기

Linux x86-64 또는 AArch64에서 네이티브 프로그램용 Jihoop, 확장 기능과
언어 도구용 Jihoop Script, 편집기 Jem을 설치합니다.

```sh
jpm install jihoop --tag v0.19.0
jpm install jihoop-script --tag v0.5.0
jpm install jem --tag v0.3.0
jem
```

[배포본](https://github.com/jihoop-lang/jem/releases/tag/v0.3.0)에는 기본 확장과
나눔고딕 글꼴이 들어 있습니다. Script 없이 편집하려면 `jem --safe-mode`로
실행하세요.

`jem --lsp first.jhp`로 [빠른 수정](editing.md#빠른-수정-체험하기)을 체험해 보세요.
오류의 원인을 읽고 제안된 변경을 검토할 수 있습니다.

## 예제 실행

Jem 저장소에서 위 버전들과 jbuild 0.2.1을 사용하세요. Jihoop Script를 직접
빌드했다면 `JIHOOP_SCRIPT`에 `jihoop-script/out/bin/jihoop-script`의
절대 경로를 지정하세요.

```sh
jihoop fetch
jbuild build
out/jem examples/init.jhps examples/hello.jhp
```

실행 전에 예제 설정 내용을 검토하세요. `init.jhps`에서 Ctrl+A와 Ctrl+Enter를 차례로 누릅니다. J가 민트색으로 바뀌면 Ctrl+Tab으로 이동한 뒤 Alt+R을 누르세요. 소스 아래에 실행 결과가 나타납니다. Alt+T로 패널을 숨깁니다.

![hello.jhp 아래에 표시된 터미널 출력](@/terminal.png)

[예제 설정](@/init.jhps) · [예제 소스](@/hello.jhp) · [문제 해결](troubleshooting.md)
