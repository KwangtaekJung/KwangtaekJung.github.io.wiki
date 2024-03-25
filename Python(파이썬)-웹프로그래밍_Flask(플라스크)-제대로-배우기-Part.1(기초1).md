# Python(파이썬) 웹프로그래밍_Flask(플라스크) 제대로 배우기 Part.1(기초1)


## 1 차시[Flask 시작하기]
- CGI
  - 2003년까지 Python Web Framework 는 주로 CGI 와 같은 방식으로 Web Server 와 대화했다.
  - CGI(Common Gateway Interface) 는 다음과 같이 동작한다.
  - 먼저 Web Server 가 Client 로 부터 HTTP Request 를 받는다.
    - Web Server 는 Request 에 대한 정보(Method, Url, Parameters, ...)를 Environment Variable 과 Standard Input 을 통해 전달하면서 Script 를 실행한다.
    - Script 는 비즈니스 로직을 수행하고 Standard Output 으로 결과를 Web Server 에게 전달한다.
    - Web Server 는 이를 다시 Client 에게 전달한다.
  - 문제는 매번 다시 스크립트를 실행하여 메모리에 적재하는 과정에서 발생하는 추가적인 시간 소요 등이었다.
  - 이 때 2003년에 Python 표준([PEP333](https://www.python.org/dev/peps/pep-0333/))인 WSGI 가 등장하게 된다.
- WSGI (Web Server Gateway Interface)
  - WSGI는 python application(python script)이 웹 서버와 통신하기 위한 표준 인터페이스이며, 파이썬 프레임워크이다.
  - 프로토콜과 비슷하게 웹서버와 파이썬 애플리케이션이 통신하기 위한 규약이라고 생각하면 된다.
  - <img src="https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/9a510455-8154-4773-8ff7-70732dacab92" width=700>
  - Nginx, Apache와 같은 서버들은 django, flask로 작성한 web application을 이해하지 못한다. 이 때 WSGI를 이용해 웹 서버와 우리가 작성한 애플리케이션이 서로 통신할 수 있다.
- WSGI Server(Middleware)
  - 웹 서비스를 개발하다 보면 공통적으로 사용하는 기능들이 있다.
  - 하지만 WSGI 자체는 서버나 프레임워크 자체가 아니라 서버가 어플리케이션과 통신하는 명세를 다루고 있는 것이기 때문에 우리가 이 기능들을 매번 개발해야 한다.
    - 쿠키, 세션, 인증, 라우팅 등
  - 이러한 기능등을 구현해 확장할 수 있게 한 것이 WSGI Middleware이다.
  - WSGI Middleware는 Web Application 의 실행 전과 후에 이러한 기능들을 추가해주고, 그 자체로도 WSGI Application 이다.
  - 대표적인 WSGI 서버로는 Gunicorn, uWSGI, Werkzeug, mod_wsgie등이 있다.

## 2 차시[Flask 실행과정]

## 3 차시[라우팅 1]

## 4 차시[라우팅 2]
- test_request_context(): Flask에 있는 메소드이며, HTTP 요청을 테스트할 수 있는 메소드
- url_for() 메소드 활

## 5 차시[웹프로그램 통신]
- 웹 프로그램 통신

- 모든 웹 프로그램은 사용자가 웹 브라우저를 이용해서 웹 프로그램이 가지고 있는 자원(상품정보, 강좌 목록...)을 요청하면 웹 브라우저가 이해할 수 있는 형태로 재가공 하거나 있는 자원 그대로 웹브라우저에게 반환해준다.

## 6 차시[파이썬 웹프로그램을 위한 통신규약]
- HTTP 통신 규약
- 파이썬을 위한 웹 프로그램의 통신 규약
  - Client <-- HTTP --> Web Server <-- CGI 규약 --> Web Program
    - CGI 규약 ==> WSGI(Web Server Gateway Interface)
      - CGI 프로그램을 하기 위한 언어는 환경 변수나 표준 입출력을 다룰 수 있는 언어라면 모두 사용 가능하지만, 실행 속도나 편의성을 고려하여 2000년대 초까지는 펄(Perl) 언어를 사용했다.
      - 소스 코드의 보안성을 위해 C, C++, 델파이와 같은 언어를 사용하는 경우도 있는데, 이 언어들은 웹에 특화된 언어가 아니기에 유지보수나 프로그램 작성에 어려움이 있었다.
      - 파이썬은 CGI 모듈을 통해 CGI 환경 변수와 CGI 표준 입출력에 직접 엑세스해서 웹프로그램을 작성할 수 있다.
      - 웹프로그램은 웹서버와는 독립적이어야 하는데, 파이썬은 WSGI 표준을 지켜 독립성을 구현해준다.
        - WSGI 표준을 따르면 웹서버의 종류와는 상관없이 동작이 된다.
  - Flask는 Werkzeug(벡자이그) 기반으로 작성된다.
    - 벡자이그는 WSGI 코어와 URL 라우팅을 지원하고 있다.

## 7 차시[파이썬 프레임워크, Jinja2 템플릿엔진]
- 마이크로 프레임워크(Micro Framework)
  - 파이썬: Flask(WSGI 구현체인 Werkzeug와 템플릿 Jinja2), Bottle
  - 루비: 시나트라(Sinatra) => 마이크로 프레임워크의 원조
  - 웹 프로그래밍에 있어서 가장 핵심적은 요소 만을 포함하고 있는 프레임워크
- 풀스택 프레임워크(Full Stack Framework)
  - 파이썬: Django, Web2py, Turbogear
  - 자바: Spring Framework
  - 루비: 레일즈(Rails)
  - 웹 프로그래밍을 할 때 필요로 하는 모든 것들을 종합적으로 갖추고 있는 프레임워크
    - 인증과 권한, ORM, 템플릿 라이브러리, 국제화와 지역화, 관리자, 보안 등의 여러 요소를 갖춤

- Jinja2 템플릿 엔진
  - Flask 설치할 때 같이 설치되기 때문에 별도 설치 불필요하다.
  - Flask의 템플릿 파일들은 기본적으로 /templates에 저장된다.

## 8 차시[Jinja2 템플릿 엔진 표현식]
- `{%` : 템플릿에서 프로그램 영역을 넣기 위해 시작하는 기호, block_start_string
- `%}` : 프로그램 영역 기술을 끝내고 프로그래밍 영역을 종료하기 위해 사용하는 기호, block_end_string 
- `{{` : 변수를 출력하기 위해 시작하는 기호, variable_start_string
- `}}` : 변수 출력이 끝나고 나서 사용하는 기호, variable_end_string
- `{#` : 주석을 넣기 위해 사용하는 기호, comment_start_string
- `#}` : 주석을 넣고 종료하기 위해 사용하는 기호, comment_end_string


## 9 차시[템플릿 상속]
- {% extends "<부모 템플릿의 이름>" %}
- {% block %} <대체할 코드> {% endblock %}
- <img src="https://github.com/KwangtaekJung/KwangtaekJung.github.io/assets/78452555/ef268dfe-1148-4346-af64-2656f7fedd2a" width=700>


## 10 차시[부트스트랩을 이용한 간단한 메뉴바 만들기]
- 여기서 부터는 나중에 수강하자!!

## 11 차시[Jinja2 템플릿 로드]

## 12 차시[Jinja2 템플릿 제어구조]

## 13 차시[Jinja2 템플릿 Super블록]

## 14 차시[Jinja2 템플릿 공백 제어]

## 15 차시[Jinja2 템플릿 이스케이핑, 매크로]

## 16 차시[Jinja2 템플릿 매크로의 특별 변수]

## 17 차시[Jinja2 템플릿 매크로 객체속성]

## 18 차시[Jinja2 템플릿 call블록 1]

## 19 차시[Jinja2 템플릿 call블록 2]

## 20 차시[Jinja2 매크로를 이용한 네비게이션 링크 1]

## 21 차시[Jinja2 매크로를 이용한 네비게이션 링크 2]
