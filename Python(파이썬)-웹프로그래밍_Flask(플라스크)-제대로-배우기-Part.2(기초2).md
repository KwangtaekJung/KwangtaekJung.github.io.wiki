### Lesson 01 라우팅 옵션 1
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

### Lesson 02 라우팅 옵션 2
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

### Lesson 03 request 객체 사용하기 1
- Flask에서 HTTP 요청과 응답을 처리하기 위해서는 Request 객체와 Response 객체를 사용한다.
- flask 모듈에서 request 클래스를 가져온다.
  ```
  @app.route('/aaa')
  def aaa():
      return "request를 이용한 변수 name 값은 {} 입니다".format(request.args.get('name'))
  ```
  - reqeust.args에서 args는 Get 방식으로 전달된 데이터만 접근할 수 있다.
  ```
  @app.route('/bbb')
  def bbb():
      nameVal = request.args.get("name", "100", type=int)
      return str(nameVal)
  ```


### Lesson 04 request 객체 사용하기 2
- request의 values 속성은 GET 또는 POST 메서드로 데이터를 보냈을 때 HTTP 메서드 타입에 상관없이 데이터를 읽어올 수 있는 속성이다.
  ```
  @app.route('/abab', methods=["GET", "POST"])
  def abab():
      return request.values.get("name", default="no data!!")
  ```

### Lesson 05 request 객체 사용하기 3
- HTTP 메세지는 웹서버와 웹브라우저간에 문자열 타입으로만 데이터를 주고 받는다. type 파라미터를 통해 변환할 수 있다.
- type의 값으로 기본 타입 외에 함수나 클래스(인스턴스)를 사용할 수 있다.
  ```
  def userDateType(date_format):
      def changeFormat(date_string):
          return datetime.strptime(date_string, date_format)
      return changeFormat

  @app.route('/ccc', methods=["GET", 'POST"'])
  def ccc():
      print(request.values.get("date", "2018-05-25", type=userDateType("%Y-%m-%d")))
      return "콘솔을 통해 확인해보세요"
  ```
- get 메서드에서 datetime 객체를 사용하기 위해서는 __call__ 메서드를 정의해야 한다.
  ```
  class userDateType:
      def __init__(self, format):
          self.format=format

      def __call__(self, *args, **kwargs):
          return datetime.strptime(args[0], self.format)


  @app.route('/ddd', methods=["GET", 'POST"'])
  def ddd():
      print(request.values.get("date", "2018-05-25", type=userDateType("%Y-%m-%d")))
      return "콘솔을 통해 확인해보세요"
  ```
- 같은 변수에 여러 개의 값이 넘어 오는 경우에는 리스트 타입으로 반환 해주면 된다.
  ```
  @app.route('/eee', methods=["GET", "POST"])
  def eee():
      print(request.values.getlist("dates", type=userDateType("%Y-%m-%d")))
      return "check console"
  ```
  ```
  [브라우저]
  http://127.0.0.1:5000/eee?dates=2018-11-12&dates=2020-10-04
  ```
  ```
  [결과]
  [datetime.datetime(2018, 11, 12, 0, 0), datetime.datetime(2020, 10, 4, 0, 0)]
  ```

### Lesson 06 MultiDict 타입 1
- MultiDict 데이터 타입: GET과 POST 메서드로 넘어온 데이터 (키, 값) 튜플 형태의 리스트 타입 ==> `[('key1', 'value1'), ('key2', 'value2')]`
- MultiDict 타입에서 제공하는 메서드
  - get, getlist, add, selist, setdefault, setlistdefault, clear, copy, deepcopy, pop, poplist, update
  ```
  from werkzeug.datastructures import MultiDict


  md = MultiDict()
  md.add("name", "Hong Gildong")
  print(md)
  md.add("data", "2000")
  print(md)
  md.setlist("dates", ["2000년", "2001년"])
  print(md)
  ```
  ```
  [결과]
  MultiDict([('name', 'Hong Gildong')])
  MultiDict([('name', 'Hong Gildong'), ('data', '2000')])
  MultiDict([('name', 'Hong Gildong'), ('data', '2000'), ('dates', '2000년'), ('dates', '2001년')])
  ```
- setdefault, setlistdefault
  - add와 거의 비슷하지만, 변수가 있을 때는 그 변수의 값을 리턴하고 없을 경우에만 데이터를 추가다.
- copy(얕은 복사): MultiDict 데이터의 변수값이 리스트 타입으로 있는 경우 그 리스트 타입의 메모리 주소를 복사한다.
- deepcopy(깊은 복사): 리스트 타입의 메모리 주소가 아니라 그 데이터를 복사한다.

### Lesson 07 MultiDict 타입 2
- append, extend의 차이
  ```
  x=[1,2,3]
  x.append([4,5])
  x
  >>> [1,2,3,[4,5]]
  ```
  ```
  y=[1,2,3]
  y.extend([4,5])
  y
  >>> [1,2,3,4,5]
  ```
  ```
  md.add('ani', ['dog', 'cat'])
  print(md)
  md_copy = md.copy()
  md_deepcopy = md.deepcopy()
  print(md_copy)
  print(md_deepcopy)
  md_copy['ani'].extend(['cat2'])
  print(md_copy)
  md_deepcopy['ani'].extend(['cat3'])
  print(md_deepcopy)
  print(md)
  ```
  ```
  [결과]
  MultiDict([('ani', ['dog', 'cat'])])
  MultiDict([('ani', ['dog', 'cat'])])
  MultiDict([('ani', ['dog', 'cat'])])
  MultiDict([('ani', ['dog', 'cat', 'cat2'])])
  MultiDict([('ani', ['dog', 'cat', 'cat3'])])
  MultiDict([('ani', ['dog', 'cat', 'cat2'])])
  ```
- pop
  - get 메소드와 유사한 동작을 하지만 기능적인 차이가 있다.
  - pop은 변수 키의 키값을 복사하는 것이 아니라 MultiDict 데이터 변수에서 변수 키를 제거하고 그 값을 리턴한다. (잘라내기 한다.)
- poplist
  - 같은 이름의 변수 키로 여러 값이 들어 있을 때 이 값들을 꺼내올 때 사용한다. 기존의 MultiDict 변수의 키는 제거된다.
- update
  - MultiDict 타입 변수에 다른 MultiDict 타입 변수의 내용을 삽입할 때 사용한다.

### Lesson 08 WSGI 표준 환경 변수
- Web Server Gateway Interface: 웹 서버와 통신하기 위한 표준 인터페이스이며, 파이썬 프레임워크이다.
- environ 사전에서 제공하는 표준 환경 변수(WSGI 환경 변수도 포함하고 있다.)
  - REQUEST_METHOD: 웹 브라우저가 보낸 요청의 처리 방식에 대한 문자열 포함
  - SCRIPT_NAME: 스크립트 파일명을 표현, FLASK에서는 빈 값으로 출력
  - PATH_INFO: URL 경로
    - 예) http://www.aaa.com/ccc/main ==> /ccc/main
  - CONTENT_TYPE: 웹 브라우저가 보낸 HTTP 요청 메시지의 바디에 포함되는 콘텐츠 형태 저장한다.
  - SERVER_NAME: 서버의 도메인 주소(IP)가 저장
    - 예) http://www.aaa.com/ccc/main ==> www.aaa.com
  - SERVER_PORT: 웹 애플리케이션이 동작하고 있는 서버 포트 번호가 저장
  - SERVER_PROTOCOL: 웹 어플리케이션이 동작하는 서버 프로토콜 버전이 표시, HTTP/1.1
  - QUERY_STRING: URL 끝에 ? 문자 뒤에 오는 문자열, 키=값의 형태로 지정
- <wsgi 전용 환경 변수>
  - wsgi.version
  - wsgi.url_scheme

### Lesson 09 Response 객체 사용하기 1
- request URL 관련 속성
  - path
  - url: 전체 url 모두 표시
  - base_url: 쿼리 스크링을 제외한 url 표
  - url_root
  - endpoint
- Response 객체를 이용한 웹브라우저에 응답하기
  - 플라스크에서 웹 브라우저에 응답을 할 때 모든 데이터는 Response 객체를 이용한다.
  - Response 객체를 이용하여 사용자 정보를 유지하기 위하여 쿠키를 설정하기도 한다.
- Response 객체를 생성할 때 사용하는 인자
  - response: 웹 브라우저에게 응답할 데이터
  - status: HTTP 상태코드
  - headers: 웹브라우저에 응답할 헤더
  - mimetype: image/jpeg, text/html과 같이 HTTP 메세지 바디가 어떤 MIME Type 데이터인지를 지정
  - content_type: 웹 브라우저에 응답하는 콘텐츠 타입을 지정, mimetype고 같은 역할을 한다.
  - dierct_passthrough: True/False 설

### Lesson 10 Response 객체 사용하기 2
- Response 클래스의 속성
  - headers: 웹 브라우저에 응답할 헤더의 데이터가 들어 있음. 이 속성의 데이터 타입은 headers 타입으로 headers의 메서드를 이용해서 응답할 헤더를 변경할 수 있다.
  - status: 웹 브라우저가 수신할 HTTP 상태 코드와 상태 메세지 값을 합친 문자열 데이터, 이 데이터는 웹 브라우저에게 보내기 전에 변경 가능하다.
  - status_code: 웹 브라우저가 받을 HTTP 상태 코드 값을 반환한다. 정확한 상태 메세지를 모를 경우 상태 코드 값만 지정하면 플라스크에서 자동으로 상태 메세지를 만들어 준다.
  - data: 웹 브라우저가 표시할 데이터를 포함한다. get_data, set_data 메서드를 이용하여 데이터를 변경한다.
  - mimetype: 웹 브라우저에 응답할 때는 일반적으로 text/html을 설정한다.
- Response 객체에서 HTTP 메세지 바디와 쿠키를 설정하는 메소드
  - get_data: 브라우저에 응답할 데이터를 반환한다.(data 속성에 있는 값을 얻어온다.)
  - set_data: 브라우저에 응답할 데이터를 변경할 때 사용한다.
  - set_cookie: 클라이언트 쿠키를 설정한다.

### Lesson 11 쿠키
- 쿠키는 기본적으로 쿠키 이름과 쿠키 값으로 구성
- 쿠키는 정해진 시간 동안 유지
- 쿠키는 지정된 웹사이트의 경로에 영향을 미친다.
- 쿠키는 지정된 도메인 주소에 영향을 미친다.
- set_cookie 인자
  - key: 쿠키 이름(쿠키를 설정할 때 반드시 이름을 지정해야 한다.)
  - value: 쿠키 값, 기본 값은 빈 문자열
  - max_age: 쿠키 지속 시간(초 단위), 기본 값은 None인데 None이면 브라우저가 닫힐 때 자동으로 쿠키가 제거된다.
  - domain: 쿠키의 영향력이 미치는 도메인 주소, 기본 값은 None이다.
  - path: 쿠키의 영향력이 미치는 웹사이트의 경로, 기본 값은 "/"이다.
- 쿠키 생성 / 삭제 확인
  ```
  @app.route("/cookie_set")
  def cookieSet():
      res = Response("Cookie Generation")
      res.set_cookie("cname", "Flask Study")
      return res

  @app.route("/cookie_out")
  def cout():
      res = Response("Cookie Delete")
      res.set_cookie("cname", expires=0)
      return res

  @app.route("/cookie_status") 
  def cstatus():
      return "cname 쿠키는 %s 값을 가지고 있습니다." % request.cookies.get("cname","")
  ```

### Lesson 12 세션
- Session: 쿠키가 클라이언트에 저장되다 보니 보안 상 위험하다. 따라서 서버에 데이터를 저장하는 방식인 세션이 많이 사용되는 추세이다.
- flask 모듈의 session 객체를 이용하여 세션을 설정한다.
- Flask 세션 관련키
  - SECRET_KEY: 비밀키
  - SESSION_COOKIE_NAME: 세션 쿠키 이름, 기본 값은 session
  - SESSION_COOKIE_DOMAIN: 세션 쿠키가 동작할 도메인 주소, 설정하지 않았을 경우 SERVER_NAME에 있는 도메인에서 동작한다.
  - SESSION_COOKIE_PATH: 세션 쿠키가 동작할 URL 경로, 기본 값은 /
  - SESSION_COOKIE_HTTPONLY: 웹어플리케이션이 HTTP 프로토콜로 동작할 때만 세션 쿠키를 웹어플리케이션에 전송한다. 기본 값은 True
  - SESSION_COOKIE_SECURE: 웹어플리케이션이 HTTPS 프로토콜로 동작할 때만 세션 쿠키를 웹어플리케이션에 전송한다. 기본 값은 False
  - PERMANENT_SESSION_LIFETIME: 세션의 유효시간을 지정한다. 기본 값은 31일
- 세션 생성 / 삭제
  ```
  from flask import Flask, request, session

  app = Flask(__name__)
  app.secret_key = "Kkk1234&"


  @app.route("/session")
  def session_set():
      session['ID'] = "Flask Test"
      return "success to set session"


  @app.route("/session_out")
  def session_out():
      del session['ID']
      return "deleted session"
  ```

### Lesson 13 make_response를 이용한 response 처리
- add_url_rule: route 데코레이터 대신에 사용하는 메서드
  ```
  from flask import Flask

  app = Flask(__name__)

  def index():
      return "Hello, Flask !!!"

  app.add_url_rule('/', 'index', index
  ```
- make_response 사용 예제
  ```
  from flask import Flask, session, request, redirect, make_response, url_for

  print("name: ", __name__)

  app = Flask(__name__)

  app.secret_key = 'Kimkim1234?'


  def index():
      response = make_response("<h1>Hello, Flask!!!</h1>")
      return response


  app.add_url_rule('/', 'index', index)


  @app.route('/login', methods=['GET', 'POST'])
  def login():
      if request.method == 'POST':
          session['username'] = request.form['username']
          return redirect(url_for('index'))
      return '''
              <h2>Login</h2>
              <form method="post">
                  <p><input type = text name = username></p>
                  <p><input type = submit value = login></p>
              </form>
              '''


  if __name__ == "__main__":
      app.run()
  ```
- response를 json으로 만들기
  ```
  works = [
      {
          'id': 100,
          'title': u'BuyGroceries',
          'description': u'Milk,Cheese,Pizza,Fruit',
          'done': False
      },
      {
          'id': 200,
          'title': u'Learn Flask',
          'description': u'Web Programming',
          'done': False
      }
  ]


  @app.route('/json', methods=['GET'])
  def get_works():
      return jsonify(works)
  ```

### Lesson 14 HTTP 요청 전후에 호출되는 데코레이터
- HTTP 요청 전후에 대한 핸들러
- Flask에서는 HTTP 요청 전후에 사용할 수 있는 데코레이터를 제공하고 있다.
  - before_first_request: 웹 프로그램이 실행된 이 후 가장 처음에 들어오는 HTTP 요청에서만 실행 ==> deprecated since Flask 2.2
  - before_request: 매번 HTTP 요청(request)이 들어올 때 마다 실행
  - after_request: 매번 HTTP 요청이 끝나고 브라우저에 응답하기 전에 실행
  - teardown_request: HTTP 요청의 결과가 브라우저에 보내진 다음에 실행
  - teardown_appcontext: HTTP 요청이 완전히 완료되면 실행 (application context 내에서 실행)

### Lesson 15 context 전역 변수
- [request를 처리하기 위해 제공되는 객체]
  - Application Context
    - current_app: 활성회된 어플리케이션의 인스턴스
    - g: request를 처리하는 동안 어플리케이션 임시 저장 정보를 사용할 수 있는 전역 객체
      - Flask 인스턴스 객체의 app_ctx_globals_class의 인스턴스 변수이다.
  - Request Context
    - request: Client에 의해 송신된 HTTP request의 contents를 관리하는 객체
    - session: 사용자 session, 어플리케이션 request 사이의 정보를 저장해서 사용하는 dict 타입 객체

### Lesson 16 로그인 처리하기
- Login form 작성
  ```
  <!DOCTYPE html>
  <html lang="en">
  <head>
      <meta charset="UTF-8">
      <title>Title</title>
  </head>
  <body>
      <h2>로그인 하기</h2>
      <form name="login" method="post" action="{{ url_for('login') }}">
          <label>이메일</label>
          <input type="text" name="email" maxlength="254" /><br />
          <label>비밀번호</label>
          <input type="password" name="pw" /><br/>
          <button type="submit">로그인</button>
      </form>
  </body>
  </html>
  ```
  ```
  @app.route('/login', methods=['GET', 'POST'])
  def login():
      if request.method == 'GET':
          return render_template('test_login.html')
      else:
          userEmail = request.form['email']
          userPw = request.form['pw']
          return "email:" + userEmail + " password:" + str(userPw)
  ```
### Lesson 17 데이터베이스 연결 1
### Lesson 18 데이터베이스 연결 2
### Lesson 19 데이터베이스 연결 3
```
from flask import *
import sqlite3

# sqlite 환경 설정
DATABASE = 'my.db'
SECRET_KEY = 'development key'
USERNAME = 'root'
PASSWORD = '1234'

app = Flask(__name__)

# sqlite 환경 설정 값을 읽어 오기
app.config.from_object(__name__)


def connect_db():
    return sqlite3.connect(app.config['DATABASE'])


def createTable(g):
    try:
        sql = "create table if not exists student(name text, count int)"
        g.db.execute(sql)
        g.db.commit()

    except Exception as err:
        print('error: ', err)


# Request Hooking(HTTP 요청 전후의 처리)
# request 처리 전에 데이터 베이스 접속 및 테이블 생성이 필요 하고,
# request 처리 후에는 데이터 베이스 접속을 종료 해야 한다.
@app.before_request
def before_request():
    g.db = connect_db()
    createTable(g)
    print("before request")


@app.teardown_request
def teardown_request(exception):
    g.db.close()
    print("end request")


@app.route('/ins')
def insertDate():
    result = "insert success"
    try:
        sql = 'INSERT INTO student(name, count) VALUES(?, ?)'
        data = ("kimkim", 22)
        g.db.execute(sql, data)
        g.db.commit()
    except Exception as err:
        result = err

    return result


@app.route('/select')
def select_stuData():
    try:
        sql = "SELECT * FROM student"
        cur = g.db.execute(sql)
        data = cur.fetchall()  # 이 때 data는 list[tuple]
        stuData = [dict(name=n, count=cnt) for n, cnt in data]

    except Exception as err:
        print('error: ', err)

    return stuData


@app.route('/')
def myTest():
    return 'hello flask!!!'

if __name__ == '__main__':
    app.run()
```
