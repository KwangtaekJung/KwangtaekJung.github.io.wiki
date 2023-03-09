### Dynamic Web Application 프로젝트 생성
- Eclipse
  - Create Dynamic Web Project
  - New Server Runtime Environment -> Apache Tomcat
- Intellij Community Edition
  - Community Edition에서는 Dynamic Web Application 프로젝트를 생성하는 Template를 제공하지 않는다.
  - maven-archetype-webapp 으로 simple web application 구조를 만들고 Smart Tomcat를 통해 Tomcat과 연동하는 형태로 개발 환경을 구성하자.
    - [[IntelliJ] 웹 프로젝트(Dynamic Web Project) 생성 및 톰캣(Tomcat) 연동](https://tychejin.tistory.com/330)
    - [intelliJ Dynamic Web Project 만들기](https://kimtongting.tistory.com/entry/intelliJ-Dynamic-Web-Project-%EB%A7%8C%EB%93%A4%EA%B8%B0)
    - [Intellij IDEA Community Edition에서 Tomcat 사용하기](https://velog.io/@youjung/Intellij-IDEA-Community-Edition%EC%97%90%EC%84%9C-Tomcat-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

### Vue Project 생성
- Vite
  - Vite는 Vue SFC를 지원하는 가볍고 빠른 최신 빌드 도구이다.
  - npm init vue@latest
- Vue CLI
  - Vue CLI는 웹팩 기반의 Vue 공식 툴체인이다.
  - npm install -g @vue/cli
  - vue create [vueProjectName]
- Dynamic Web Project + Vue CDN
  - CDN에서 Vue를 사용하는 형태
  - 스크립트 태그를 통해 CDN에서 직접 Vue를 사용할 수 있다.
  - `<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>`

***

### 기본 개념
- Web Server
  - Apache HTTP Server
  - IIS
  - NGINX
  - Express on Node.js
- WAS (Web Application Server)
  - Tomcat
    - 웹 서버와 연동하여 실행할 수 있는 자바 환경을 제공하여 자바서버 페이지(JSP)와 자바 서블릿이 실행할 수 있는 환경을 제공한다.
    - 톰캣은 관리툴을 통해 설정을 변경할 수 있지만, XML 파일을 편집하여 설정할 수도 있다. 
    - 그리고, 톰캣은 HTTP 서버도 자체 내장하기도 한다.
- Node.js
  - Chrome V8 JavaScript 엔진으로 빌드된 JavaSCript Runtime 이다.
  - JavaScript를 서버 사이드에서도 실행할 수 있도록 만든 JavaScript 실행기이다.
  - 내장 HTTP 서버 라이브러리를 포함하고 있어 웹 서버에서 아파치 등의 별도 소프트웨어 없이 동작하는 것이 가능하다.
  - 참고
    - https://hanamon.kr/nodejs-%EA%B0%9C%EB%85%90-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0/
- Express
  - 웹 및 모바일 애플리케이션을 위한 일련의 강력한 기능을 제공하는 간결하고 유연한 Node.js 웹 애플리케이션 프레임워크이다.
  - 사실 상 Node.js의 표준 웹 서버 프레임워크로로 불린다.
  - Http 모듈을 내장하고 있어 별도의 웹 서버가 없이도 구동 가능하지만, Node.js는 기본적으로 정적 파일을 읽을 수 없는 등 http 모듈만으로 웹서버를 구현하는 건 한계가 있다.
  - 참고
    - https://ninjaggobugi.tistory.com/9
    - https://selosele.github.io/2020/11/23/nodejs-create-webserver/

- Vue.js
  - ....
  - [[Vue] 웹서버 배포하기 1](https://jay-ji.tistory.com/57)