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
  - Project => Project 별로 새로운 Window로 구동 된다.
  - Module
  - Facet
  - Library
  - SDK
  - Path variable
- IntelliJ IDEA에서 자바 프로젝트 생성하기
- IntelliJ IDEA 설정 및 간략한 사용 방법 소개
  - Maven 은 내장된 것 말고 설치한 것으로 사용하자. (어느 것을 사용해도 관계는 없음.)
  - Build는 Intellij 내장 방식을 이용하자.
- Maven을 이용한 웹 프로젝트 생성하기
  - Maven Web Project 생성
  - Maven Archetype 이용한다. => org.apache.maven.archetypes:maven-archetype-webapp
- Maven 빌드 소개
  - clean
  - compile
  - package : war 파일로 패키
  - install : repository에 결과물을 복사해 놓는다.
- IntelliJ IDEA에 플러그인 설치하기 - Smart Tomcat
  - Ultimate 버전에서는 플러그인 설치 불필요
  - Smart Tomcat Plug in 설치
  - Run/Debug Configuration에서 Smart Tomcat 타입의 Configuration 생성한다.
    - Tomcat Server
    - Deployment directory
    - Use classpath of module
    - Context path

## 섹션 2. 첫번째 Servlet과 JSP 생성하기
4강 ∙ 25분
- Servlet API 사용하기
- Servlet 파일 생성 및 등록하기
- Servlet 파일 빌드 및 실행하기
- JSP 파일 생성 및 실행하기

## 섹션 3. 웹 애플리케이션을 위한 개발 환경 및 운영 환경의 이해
3강 ∙ 28분
- 서버 개발/운영 환경 소개
  - Local
  - Dev
  - Integration
  - QA (품질 검증 단계, Test, UAT라고도 함)
  - Staging
  - Production
- Maven 빌드와 Tomcat Server에 배포하기
  - mvn clean compile package
  - 패키징된 war 파일을 Tomcat Server의 webapps 폴더 복사
  - Tomcat 기동: %TOMCAT_HOME%\bin\startup.bat
  - Tomcat Server Manager 이용하기
    - Tomcat Server Shutdown (shutdown.bat)
    - %TOMCAT_HOME%\conf\tomcat-user.xml 수정 (role 활성화 및 user 등록)
    - Tomcat Server 구동 (startup.bat)
    - localhost:8080/manager 접속
- 실습) 샘플 웹 애플리케이션 배포하기

## 섹션 4. Spring Boot를 이용한 웹 애플리케이션 개발
3강 ∙ 16분
- Spring Boot 소개
  - Java Application을 쉽게 개발할 수 있도록 지원하는 경량프레임워크
    - Stand-alone, Enterprise Applicastion 개발 가능
    - Embed Tomcat, Jetty, Undertow
    - spring-boot-starter 제공 (간단한 설정)
    - 다양한 라이브러리 (3rd party libraries)
- Spring Boot를 이용한 웹 애플리케이션 생성하기
  - mvn spring-boot:run
- 강의를 마치며