## VM arguments
- JVM에 전달되는 인수로 JVM 실행 방법을 구성하고 조정하는 데 사용
  - -X 옵션 : JVM에서 사용할 수 있는 메모리양 수정 등…
  - -D 옵션 : 자바 클래스에서 사용할 수 있는 시스템 속성 정의
    - e.g. -DKey = Value 쌍 형태
    - System.getProperty(key) 사용해 호출

## Program arguments
- 애플리케이션에 전달되는 인수
- main(String args[]) method의 args배열을 통해 접근 가능
