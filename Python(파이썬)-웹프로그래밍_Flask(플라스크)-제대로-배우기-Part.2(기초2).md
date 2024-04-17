### 라우팅 옵션 1
- HTTP 타입이 달라도 하나의 뷰함수 사용하기
  ```
  @app.route("/aurl', methods=['GET', 'POST'])
  def ccc():
      pass
  ```
- route 데코레이터에 methods 인자가 없으면 뷰함수는 GET 요청만을 처리하게 된다.
- URL 변수에 기본값 할당하기
  ```
  @app.route("/aaa", defaults={'page':'index'})
  @app.route("/aaa/<page>')
  ```
  - 브라우저에서 /aaa/를 호출한 경우에는 /aaa/index 형태의 주소를 호출한 것과 같다.

### 라우팅 옵션 2
- redirect_to
  - 라우팅을 할 때 많이 사용하는 옵션 중에 하나 redirect_to
  ```
  from flask import Flask

  app = Flask(__name__)


  @app.route("/aaa", redirect_to='/new_aaa')
  def aaa():
      return "/aaa page!!"


  @app.route("/new_aaa")
  def new_aaa():
      return '/new_aaa page!!"'


  if __name__ == '__main__':
      app.run()
  ```
  - redirect_to 옵션에 다른 url이 아닌 함수를 전달하는 방법
    - 함수를 전달하기 위해서는 미리 함수를 정의 해둬야 한다.
    - 정의된 함수의 첫 번째 인자는 필수적으로 adapter 이어야 한다.
  ```
  from flask import Flask

  app = Flask(__name__)


  def redirect_new_aaa(adapter, p1, p2):
      return "/new_aaa/{0}/{1}".format(p1, p2)


  @app.route("/aaa/<p1>/<p2>", redirect_to=redirect_new_aaa)
  def aaa(p1, p2):
      return "/aaa page"
 

  @app.route("/new_aaa/<p1>/<p2>")
  def new_aaa(p1, p2):
      return "/new_aaa/{0}/{1} => This is redirected page.".format(p1, p2)


  if __name__ == '__main__':
      app.run()
  ```

### request 객체 사용하기 1

### request 객체 사용하기 2

### request 객체 사용하기 3

### MultiDict 타입 1

### MultiDict 타입 2

### WSGI 표준 환경 변수

### Response 객체 사용하기 1

### Response 객체 사용하기 2

### 쿠키

### 세션

### make_response를 이용한 response 처리

### HTTP 요청 전후에 호출되는 데코레이터

### context 전역 변수

### 로그인 처리하기

### 데이터베이스 연결 1

### 데이터베이스 연결 2

### 데이터베이스 연결 3