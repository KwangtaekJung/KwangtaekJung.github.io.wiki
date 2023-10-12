# (개정판) 웹 애플리케이션 개발을 위한 IntelliJ IDEA 설정
25 강의 2시간 44분

## 섹션 0. Web Application을 개발하기 위한 환경 준비
9강 ∙ 43분
- 강의 소개 및 목차
- 웹 애플리케이션 개발을 위한 필수 SW 소개
  - java : https://openjdk.org/projects/jdk/18/
  - Maven
  - Tomcat
  - Intellij
- JDK와 프로젝트 관리를 위한 Maven 소개
  - Apache sof5rware foundation에서 개발한 java 기반 프로젝트 관리
  - 프로젝트의 컴파일, 빌드, 테스트, 배포, 실행
  - 서버 측 Deploy 자원과 라이브러리 관리
- 웹 애플리케이션 실행을 위한 Tomcat Server 소개
  - 웹 애플리케이션 실행을 위한 Web Application Server
  - 웹 애플리케이션과 서버 환경을 만들어 동작 시키는 SW
    - Apache Tomcat
    - Jboss
    - Jetty
    - Netty (비동기 방식을 지원하는 웹 서버)
- 통합 개발 도구 - IntelliJ IDEA Community 소개
- 필수 SW 설치 ① - JDK
  - OpenJDK 18.0.2 .zip 다운로드
  - 환경 변수
    - JAVA_HOME 환경 변수 설정
    - path 환경 변수에 bin 폴더 추가
- 필수 SW 설치 ② - Maven
  - https://maven.apache.org  -> zip 파일로 다운로드
  - MAVEN_HOME 환경 변수 추가
  - path 환경 변수에 bin 폴더 추가
- 필수 SW 설치 ③ - Tomcat
  - https://tomcat.apache.org -> tomcat9 버전, Core의 64-bit Windows zip 파일 다운로드
  - Apache Tomcat 실행
    - startup.bat 실행 (linux: startup.sh) => 별도 터미널이 뜨면서 수행됨.
  - Apache Tomcat 종료
    - 별도로 실행된 터미널을 닫거나 shutdown.bat 실행한다.
- 필수 SW 설치 ④ - IntelliJ IDEA Community

## 섹션 1. IntelliJ IDEA Community의 시작
6강 ∙ 49분
- IntelliJ IDEA 살펴보기
- IntelliJ IDEA에서 자바 프로젝트 생성하기
- IntelliJ IDEA 설정 및 간략한 사용 방법 소개
- Maven을 이용한 웹 프로젝트 생성하기
- Maven 빌드 소개
- IntelliJ IDEA에 플러그인 설치하기 - Smart Tomcat

## 섹션 2. 첫번째 Servlet과 JSP 생성하기
4강 ∙ 25분
- Servlet API 사용하기
- Servlet 파일 생성 및 등록하기
- Servlet 파일 빌드 및 실행하기
- JSP 파일 생성 및 실행하기

## 섹션 3. 웹 애플리케이션을 위한 개발 환경 및 운영 환경의 이해
3강 ∙ 28분
- 서버 개발/운영 환경 소개
- Maven 빌드와 Tomcat Server에 배포하기
- 실습) 샘플 웹 애플리케이션 배포하기

## 섹션 4. Spring Boot를 이용한 웹 애플리케이션 개발
3강 ∙ 16분
- Spring Boot 소개
- Spring Boot를 이용한 웹 애플리케이션 생성하기
- 강의를 마치며