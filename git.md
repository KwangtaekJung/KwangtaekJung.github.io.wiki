- [git stash](#git-stash)

## git stash
```
git stash list [<log-options>]
git stash show [-u|--include-untracked|--only-untracked] [<diff-options>] [<stash>]
git stash drop [-q|--quiet] [<stash>]
git stash ( pop | apply ) [--index] [-q|--quiet] [<stash>]
git stash branch <branchname> [<stash>]
git stash [push [-p|--patch] [-S|--staged] [-k|--[no-]keep-index] [-q|--quiet]
	     [-u|--include-untracked] [-a|--all] [-m|--message <message>]
	     [--pathspec-from-file=<file> [--pathspec-file-nul]]
	     [--] [<pathspec>…​]]
git stash clear
git stash create [<message>]
git stash store [-m|--message <message>] [-q|--quiet] <commit>
```
- git stash list `=>stash로 저장된 내용 확인`

- git stash save 'stash message' `=>stash 저장, 개별 파일들은 따로 저장이 불가`
  - git stash save -u `=>untracked file도 적용`
  > 기본적으로 git stash 는 git이 tracking하고 있는 파일에 한해 적용된다.

- git stash push `=>stash 저장, 개별 파일들 저장 가능`
  - git stash push -m "only file1" ./file1
  > 주석을 포함하고 싶을 경우 -m 옵션 추가

- git stash apply [stash num] `=>stash 복원, 복원 시 저장된 내용 유지`
- git stash pop [stash num] `=>stash 복원, 복원 시 저장된 내용 삭제`

- git stash clear `=>stash에 저장된 내용 전부 삭제`
- git stash drop `=>개별 stash 저장 내용을 삭제`

## 로컬 저장소와 원격 저장소 연동
- git remote add origin Repository URL ==> origin은 원격저장소의 이름(별칭)인데 다른 이름으로 해도 된다.
- git remote -v
- git remote remove origin ==> 연동 해제

## 원격 저장소의 정보를 조회 
  - 현재 브렌치의 원격 추적(tracking)에 대한 정보도 포함되어 있다.
  - git remote show origin 


## 원격 브렌치 기준으로 로컬 브렌치 생성하기
- 원격 브렌치와 같은 이름으로 로컬 브렌치 생성
  - git branch -t origin/main
- 원격 브렌치와 다른 이름으로 로컬 브렌치 생성
  - git branch -b my-branch origin/main
  - 이 때 추적하는 remote branch는 origin/main 이다.
  - remote branch에 my-branch를 만들고 싶으면,
    - git branch push -u origin my-branch  `=> my-branch 원격 브렌치 생성하면서 추적하는 로컬에서 추적하는 원격 브렌치도 my-brach로 설정한다.`
    - 참고로, 이미 remote branch(aaaa)가 만들어져 있고 여기를 추적하도록 설정하고 싶다면,
      - git branch --set-upstream-to=origin/aaaa aaaa

## git config
- git config 설정
  - git config --global user.name XXXXX
  - git config --global user.email XXXXX
  - git config --global credential.helper store
  - git pull 등의 명령어 수행 시 최초 1회만 Username/Passwrod 설정하면 이후부터는 입력하지 않아도 됨.
- git config 파일 위치  
윈도우 시스템에서 Git 설정 파일은 시스템, 글로벌, 로컬 세 가지 범주로 분류되며 각각 다른 위치에 저장됩니다. Git 버전과 설치 환경에 따라 경로가 달라질 수 있으므로 실제 위치 확인을 위한 명령어도 함께 제공합니다.

  - 시스템 설정 (System)
    - 모든 사용자에게 적용되는 설정으로 Git 설치 경로와 연관:
bash
```
# 최신 Git 버전 (2.x+)
C:\Program Files\Git\etc\gitconfig

# 레거시 버전 (1.x)
C:\Program Files\Git\mingw64\etc\gitconfig

# 포터블 버전
C:\ProgramData\Git\config [1][2][7]
```
  - 글로벌 설정 (Global)
    - 개별 사용자 전용 설정 파일 위치:
```
# 기본 위치
C:\Users\<사용자명>\.gitconfig

# MSYS2/Cygwin 환경
C:\msys64\home\<사용자명>\.gitconfig

# 특정 애플리케이션(예: Emacs) 사용 시
C:\Users\<사용자명>\AppData\Roaming\.gitconfig [1][3][4]
```
  - 로컬 설정 (Local)
    - 특정 Git 저장소에만 적용:
  ```
  <저장소-경로>\.git\config
  ```
  - linux 위치
    ```
    local: .git/config
    global: ~/.gitconfig
    ```
  - git credential 파일 위치
    - ~/.git-credentials

- git config 설정 파일 확인
  - git config --list --show-origin  `->모든 설정 파일 위치 확인`
  - git config --list --system --show-origin   `->시스템 설정만 확인`

- 설정 파일 우선 순위
  - 로컬 > 글로벌 > 시스템 순으로 적용되며, 충돌 시 상위 계층 설정이 우선합니다.

- git remote url 변경하기
  - `git remote set-url origin https://github.com/youngjinmo/youngjinmo.github.io.git`
    - https : https://github.com/USERNAME/REPOSITORY.git
    - SSH : git@github.com:USERNAME/REPOSITORY.git

### 참고
- [git push -u 옵션 사용 이유](https://wotres.tistory.com/entry/git-push-u-%EC%98%B5%EC%85%98-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0)  
- [git log 명령어](https://dololak.tistory.com/338)  
- [git config/ committer / author](https://dololak.tistory.com/338)  
- [git 자주 사용하는 명령어 옵션](https://dduruddung.tistory.com/entry/git-%EC%9E%90%EC%A3%BC%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)  
- [Git push가 안되는 경우 (fatal:refusing to merge unrelatd histories)](https://gdtbgl93.tistory.com/63)
- [[Git] Merge 이해하기 (Merge / Squash and Merge / Rebase and Merge)](https://im-developer.tistory.com/182) => 이것 참고할 것
- [GitHub의 Merge, Squash and Merge, Rebase and Merge 정확히 이해하기](https://meetup.toast.com/posts/122)
- [git merge와 git rebase의 차이](https://codecamper.me/blog/41/)
- [git stash 사용하기](https://postlude.github.io/2019/01/20/git-stash/)
- [Git remove untracked files](https://www.datree.io/resources/git-remove-untracked-files)
- [main의 변경 사항 적용시키기](https://doing7.tistory.com/7)