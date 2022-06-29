HTTP 요청 메시지를 통해 클라이언트에서 서버로 데이터를 전달하는 방법
* GET - 쿼리 파라미터
* POST - HTML Form
* HTTP message body에 데이터를 직접 담아서 요청

HTTP 응답 데이터
* 단순 텍스트 응답
* HTML 응답
* HTTP API - MessageBody JSON 응답

V1 - FrontController 도입
* 프론트 컨트롤러 서블릿 하나로 클라이언트의 요청을 받음 / 요청에 맞는 컨트롤러 찾아서 호출 -> 입구를 하나로
* 프론트 컨트롤러를 제외한 나머지 컨트롤러는 서블릿을 사용하지 않아도 됨
* 컨트롤러 인터페이스를 이용해(다형성) 컨트롤러들을 구현한다.
* 프론트 컨트롤러는 이 인터페이스를 호출해서 구현과 관계없이 로직의 일관성을 가져갈 수 있다.

V2 - View 분리
* 모든 컨트롤러에서 뷰로 이동하는 부분을 분리하기 위해서 뷰를 처리하는 객체를 만든다.
* 컨트롤러 인터페이스의 반환 타입을 `MyView`로 하고 프론트 컨트롤러는 호출 결과로 `MyView`를 반환 받는다.
* `view.render()`를 호출하면 `forward`로직을 수행해서 JSP가 실행된다.

V3 - Model 추가
* 서블릿 종속성 제거 - 컨트롤러에서 필요하지 않은 HttpServletRequest, HttpServletResponse을 없앤다.
* 요청 파라미터 정보는 Map으로 대신 넘긴다.
* request 객체를 Model로 사용하는 대신에 별도의 Model 객체를 만들어서 반환
* 구현하는 컨트롤러는 서블릿 기술을 전혀 사용하지 않는다.
* 뷰 이름 중복 제거 - 뷰 이름중에 중복인 부분 `/WEB-INF/views/`와 `.jsp`
* 컨트롤러는 뷰의 논리 이름(new-form)을 반환, 실제 물리 위치(/WEB-INF/views/new-form.jsp)는 프론트 컨트롤러에서 처리한다.