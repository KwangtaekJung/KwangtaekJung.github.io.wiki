## 한글 깨짐 설정 방법
- Test에서 작성한 한글 함수 이름이 Run 탭에서 깨질 때  
  - Intellij Help > Edit Custom VM Options > -Dfile.encoding=UTF-8 추가  
- 

### Console 로그 색상 지정
- Run/Debug Configurations > VM options : -Dspring.output.ansi.enabled=ALWAYS