# 편집기에서 hello.jhp 실행하기

리눅스의 Jem 저장소에서 Jihoop, Jihoop Script와 jbuild를 준비하세요. Vulkan 1.1, glibc 2.34 이상과 libxkbcommon이 있는 Wayland 세션을 사용합니다.

## 예제 실행

```sh
jihoop fetch
jbuild build
out/jem examples/init.jhps examples/hello.jhp
```

실행 전에 예제 설정 내용을 검토하세요. `init.jhps`에서 Ctrl+A와 Ctrl+Enter를 차례로 누릅니다. J가 민트색으로 바뀌면 Ctrl+Tab으로 이동한 뒤 Alt+R을 누르세요. 소스 아래에 실행 결과가 나타납니다. Alt+T로 패널을 숨깁니다.

![hello.jhp 아래에 표시된 터미널 출력](@/terminal.png)

[예제 설정](@/init.jhps) · [예제 소스](@/hello.jhp) · [문제 해결](troubleshooting.md)
