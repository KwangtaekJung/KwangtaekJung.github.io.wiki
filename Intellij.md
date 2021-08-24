#### 한글 깨짐 설정 방법
- Test에서 작성한 한글 함수 이름이 Run 탭에서 깨질 때  
  - Intellij Help > Edit Custom VM Options > -Dfile.encoding=UTF-8 추가  
- 

#### Console 로그 색상 지정
- Run/Debug Configurations > VM options : -Dspring.output.ansi.enabled=ALWAYS

#### 디버그 모드에서 H2 Console 멈춤 현상
- 중단점 설정이 All로 되어 있을 경우 VM 전체가 멈추므로 H2 Console도 멈춘다.
  - 중단점 우클릭 Thread 단위로 변경하면 됨.

Intelij의 Project, Module, sourceDir 과 Gradle의 Project,Module,sourceSet 구분, 차이점