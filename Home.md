HTTP 요청 메시지를 통해 클라이언트에서 서버로 데이터를 전달하는 방법
* GET - 쿼리 파라미터
* POST - HTML Form
* HTTP message body에 데이터를 직접 담아서 요청

HTTP 응답 데이터
* 단순 텍스트 응답
* HTML 응답
* HTTP API - MessageBody JSON 응답

* V1 - FrontController 도입
* 컨트롤러 인터페이스를 이용해(다형성) 컨트롤러들을 구현한다.
* 프론트 컨트롤러는 이 인터페이스를 호출해서 구현과 관계없이 로직의 일관성을 가져갈 수 있다.
* V2 - View 분리
* 모든 컨트롤러에서 뷰로 이동하는 부분을 분리하기 위해서 뷰를 처리하는 객체를 만든다.
* 컨트롤러 인터페이스의 반환 타입을 `MyView`로 하고 프론트 컨트롤러는 호출 결과로 `MyView`를 반환 받는다.
* `view.render()`를 호출하면 `forward`로직을 수행해서 JSP가 실행된다.