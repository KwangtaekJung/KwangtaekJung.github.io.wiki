## 섹션 7: 코드 자동 완성
### 다양한 자동 완성, Live Template
- 심볼 완성
  - `Alt + Enter`
- 기본 완성
  - `Ctrl + (Alt) + Space`
- Hipple 완성
  - `Alt + (Shift) + /`
- Intentions
  - `Alt + Enter`를 통해 자동 완성
- Postfix Completion
  - `arg. + 구문` + Enter
  - 예) `abcd.print + Enter` ==> print(abcd)
- Surround With
  - `Ctrl + Alt + T`
- Live Template
  - 템플릿 등록 -> 키설정 -> 사용

## 섹션 8: 기타 유용한 기능
### 코드 스타일, 북마크 기타 실행, 뷰모드, 추천 플로그인 설치 및 사용
- Code Style
  - `Ctrl + Alt + L`
  - `Ctrl + Alt + Shift + L`
- Bookmarks
  - `F11` => Bookmark 등록
  - `Ctrl + F11` => 특정 키로 Bookmark 등록
  - `Shift + F11`

- Always Select Opened File

- Run/Debug Configuration

- View Mode
  - `Ctrl + Back Quote`

- 추천 Plugin
  - Translator  => 번역
  - .ignore
    - File > New > ignore File > gitignore(여러 가지 선택 가능)
  - [Top downloads for PyCharm Professional](https://plugins.jetbrains.com/search?orderBy=downloads&products=pycharm)

## 섹션 9: Pycharm & github 함께 배우기
### 로컬스토리지, git 설정, 저장소 Push Git 프로젝트 생성 및 전환, Github Gist 사용법
- Local History
  - `Alt + Back Quote`  > Local History
- Git
  - Settings > Version Control > GitHub > Add account
  - 현재 프로젝트를 Git으로 형상 관리 하기
    - 방법1) VCS > Enable Version Control Integration ==> 이미 GitHub에 만들어져 있는 Repository로 Push 한다.
    - 방법2) VCS > Share Project On GitHub ==> GitHub에 새로운 Repository를 만든다.
  - 로컬에서 형상 관리 연동 해제하기
    - 방버1) .git 폴더를 수동으로 삭제한다.
    - 방법2) Terminal에서 하는 방법
      ```
      git remote -v   ==> 현재 연동 확인
      git remote remove 원격저장소이름
      ```
    - 방법3) IDE에서 하는 방법
      - Settings > Version Control > Directory Mappings에서 연동 해제를 원하는 Directory remove
- Gitgist
### VCS Operation, Branches 이해, Git 명령어 이해 및 실무 실습