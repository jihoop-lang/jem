# Jem

코드를 편집하고 터미널에서 실행한 뒤 Git 변경 사항까지 한 창에서 검토하세요.

- [Jem 실행](start.md)
- [예제 보기](#예제)

## 가이드

- [파일과 버퍼](editing.md) ![](@/jihoop/folder.svg) 열어 둔 파일과 메모를 오가며 문자열을 찾고 편집하던 위치로 돌아갑니다.
- [Jem 꾸미기](appearance.md) 탭과 버튼을 원하는 곳에 배치하고 내장 터미널의 테마를 따로 고릅니다.
- [내장 터미널](terminal.md) ![](@/jihoop/computer.svg) 코드 아래에 셸을 열고 패널을 숨긴 뒤에도 빌드 결과를 확인합니다.
- [Git 작업공간](git.md) ![](@/jihoop/branch.svg) 여러 저장소를 한눈에 보고 작업 전후의 차이와 커밋할 내용을 확인합니다.

## 예제

편집기 안에서 프로그램을 실행하고, 그림과 소스를 나란히 열거나 파일의 변경 내역을 확인해 보세요.

### Markdown 편집

![파일 탐색기와 원문, 미리보기를 띄운 Jem](@/markdown-preview.png)

**Alt+E**로 파일 트리를 열고, **Ctrl+Shift+M**으로 결과를 확인하세요.
**Ctrl+Shift+O**로 제목을 찾아 이동할 수 있습니다. [Markdown 미리보기 →](editing.md#markdown-미리보기)

### hello.jhp 실행

![hello.jhp 아래에 실행 결과를 띄운 Jem](@/terminal.png)

예제 설정에서 Alt+R로 현재 파일을 실행합니다. [시작하기 →](start.md)

### 비교식 고치기

![조건식에 ==가 필요한 이유를 설명하는 화면](@/quick-fix.png)

Ctrl과 마침표(.)를 함께 눌러 오류가 난 이유와 제안된 변경을 확인하세요. [빠른 수정 체험하기 →](editing.md#빠른-수정-체험하기)

### 변경 사항 검토

![여러 작업 트리와 한글 변경 내역](@/git.png)

Alt+G를 누르고 파일을 선택한 뒤 Enter로 차이를 크게 봅니다. [Git 작업공간 →](git.md)

### 이미지 확인

![배율 조절 버튼이 있는 이미지 탭](@/images.png)

1로 원본 크기를 보고 F로 창에 맞춥니다. [이미지 탭 →](images.md)

## 참고 자료

- [Jihoop 명령](extensions.md) 직접 만든 명령을 단축키에 연결하고 F5로 다시 읽습니다.
- [이미지 탭](images.md) 이미지 원본을 유지하면서 확대하고 GIF 재생을 조절합니다.
- [문제 해결](troubleshooting.md) 예제 단축키를 복구하고 저장하지 않은 버퍼를 찾습니다.
- [jterm](https://jihoop-lang.github.io/jterm/ko/) 하단 패널에서 동작하는 터미널입니다.
- [GitHub ↗](https://github.com/jihoop-lang/jem) Jem 소스 코드와 예제, 테스트 계획을 살펴보세요.
