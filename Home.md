1514007 김도현 
웹프레임워크 과제 
helloMVC register 구현

회원 가입 구현을 위해 필요한 정보인 아이디, 비밀번호, 이름, 성별, 이메일 정보를 받는 registerForm.jsp을 작성

정보를 받고 회원가입을 수행해 줄 Doregister.java 구현 post 방식으로 정보를 전달했기 때문에 doPost()로 처리 

request.getParameter()를 이용해 정보를 변수에 넣어준 뒤 CustomerService 객체를 생성, 싱글톤 패턴이므로 getInstance() 호출을 통해
instance를 반환 받음 

CustomerService.java에 register() 메서드를 구현, 변수에 저장해둔 정보들을 인자로 전달해 준 뒤, 

addCustomer() 메서드 호출을 통해 Map에 전달 받은 정보들을 저장해줌 Customer 객체에 Map의 키인 id를 저장해준 뒤 customer를 반환 

id를 찾지 못한 경우 null 반환, error페이지로 이동 

service.register() 호출을 통해 정보를 Map에 저장하고 id값을 반환받음 

반환 받은 id값을 Customer에 저장 

customer에 값이 있다면 registerSuccess.jsp로 이동, request.setAttribute()를 이용해 jsp파일에 id 값을 전달 

registerSuccess.jsp에서 전달받은 id값을 이용, customer Map에 접근하여 회원가입 정보들을 출력해서 보여줌


아쉬운 점

한글이 깨지는 현상이 발생하여 한글 정보는 전달이 불가능 

이클립스와 jsp파일들의 속성을 UTF-8로 변환해 보았지만

계속 같은 문제가 발생 개선 필요
