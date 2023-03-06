- [Usage 보기 설정](#Usage-보기-설정)
- [Terminal에서 insert mode 빠져 나오는 방법](#Terminal에서-insert-mode-빠져-나오는-방법)
- [한글 깨짐 설정 방법](#한글-깨짐-설정-방법)
- [Console 로그 색상 지정](#Console-로그-색상-지정)
- [디버그 모드에서 H2 Console 멈춤 현상](#디버그-모드에서-H2-Console-멈춤-현상)
- [Intelij의 Project Structure](#Intelij의-Project-Structure)
- [SQL Dialect와 Data Source 설정 방법](https://atoz-develop.tistory.com/entry/IntelliJ-SQL-Dialect%EC%99%80-Data-Source-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95)

*** 

#### Usage 보기 설정
- Settings > Inlay Hints > Java > Code vision > Usages 

#### Terminal에서 insert mode 빠져 나오는 방법
- IntelliJ의 Terminal에서 git commit 시 에디터가 vim으로 되어 있을 때 ESC 키가 Switch Focus to Editor 설정되어 있으면 insert mode 에서 빠져 나 올 수 없다.
- Go to "Settings | Tools | Terminal" and click "Configure terminal keybindings".
- Find "Plug-ins | Terminal | Switch Focus To Editor" action and change its keyboard shortcut (by default "Escape") via context menu.
- Keybindings are IDE wide, so no need to change it for each project.

#### 한글 깨짐 설정 방법
- Test에서 작성한 한글 함수 이름이 Run 탭에서 깨질 때  
  - Intellij Help > Edit Custom VM Options > -Dfile.encoding=UTF-8 추가  
- 

#### Console 로그 색상 지정
- 방법1) Run/Debug Configurations > VM options : -Dspring.output.ansi.enabled=ALWAYS
- 방법2) Spring Boot를 사용한다고 했을 때: applicatino.properties에 spring.output.ansi.enabled=ALWAYS 추가

#### 디버그 모드에서 H2 Console 멈춤 현상
- 중단점 설정이 All로 되어 있을 경우 VM 전체가 멈추므로 H2 Console도 멈춘다.
  - 중단점 우클릭 Thread 단위로 변경하면 됨.

#### Intelij의 Project Structure
- 모든 Porject는 Module 단위로 이루어져 있다. Project도 Module의 하나일 뿐이다. 최상에 있는 Module이 Project가 된다.
- IntelliJ에서 사용하는 Project, Module, Sources, Tests, Resources, Test Resources, Excluded ??
  - 예를 들어 Gradle Porject 생성하면 다음과 같이 구성된다. 
    - Project 아래 Main, Test Module로 구성되고 Main, Test에만 Source Folders, Resource Folders가 설정된다.
    - Project의 Content Root는 Module로써 위치 정보만 갖고 Source Folders 등은 설정되지 않는다. Excluded Folders는 설정된다.
    - output path는 IntelliJ는 기본적으로 out 폴더에 만든지만,
      - IntelliJ는 IntelliJ or Gradle에 따른 Build and Run 설정을 변경할 수 있고 그에 따라 output 폴더도 변경된다.
    - Gradle 관점에서 Project, Module, sourceSet과 어떻게 매칭되나?? 
  - 단일 Module일 경우에는 해당 Module이 Module이자 Project가 된다.