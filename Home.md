Spring Testing
=====
### TDD(Test Driven Development) 
- 테스트 주도 개발
- TDD 개발 주기
  - Red: 실패하는 코드 작성
  - Green: 테스트 코드를 성공하기 위한 실제 코드 작성
  - Yellow: 리팩토링 수행
- 테스트 코드를 작성 한 뒤 실제 개발코드를 작성
- 코드의 버그가 줄어들고 코드 품질 향상
- 테스트를 진행 함에 따라 모듈간의 의존성을 파악 할 수 있고 설계가 변경되는 일 방지
- 디버깅 시간 단축
- 추가 개발시 기존 코드에 어떠한 영향이 가는지 확인이 가능하여 추가 개발 시간 단축

<br/>

### BDD(Behaviour Driven Development)
- 행위주도개발
- 시나리오 기반의 테스트 케이스이므로 메소드 단위 테스트는 권장하지 않음
- Given, When, Then 구조의 패턴을 가짐
  - Feature: 테스트에 대상의 기능/책임을 명시
  - Scenario: 테스트 목적에 대한 상황을 설명
  - Given: 시나리오 진행에 필요한 값을 설정
  - When: 시나리오를 진행하는데 필요한 조건을 명시
  - Then: 시나리오를 완료했을 때 보장해야 하는 결과를 명시

<br/>

### 단위 테스트
> 모듈 혹은 애플리케이션의 코드 단위가 예상대로 동작을 하는지 확인하는 반복적인 행위. 이를 통해서 코드 변경으로 인하여 문제가 발생 할 경우, 빠르게 파악을 하고 수정 할 수 있다

<br/>

### 통합 테스트
> 단위 테스트가 끝난 모듈의 서로간의 상호작용이 제대로 작동을 하고 있는지 테스트 하는것

<br/>

### 부하 테스트
> 애플리케이션의 사양 및 한계치를 확인하기 위한 테스트.

<br/>

### 모의 객체(Mock Object)
> 테스트 수행에 필요한 모듈 혹은 외부 서비스를 실제 사용하는 모듈로 사용하지 않고 이들의 모듈을 정상적으로 수행되는 것처럼 가짜 모듈을 작성하여 테스트를 할 수 있게 사용되는 객체

<br/>

### Spring 에서 제공되는 모의 객체
- [Environment][springTestEnvironment]: 환경 및 Property 테스트
- [JNDI][springTestJNDI]: JNDI 환경 설정 테스트
- [Servlet API][springTestServletAPI]: 웹 컨텍스트, 컨트롤러, 필터 테스트
- [Spring Web Reactive][springTestWebReactive]: WebFlux 테스트

[springTestEnvironment]: https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#mock-objects-env
[springTestJNDI]: https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#mock-objects-jndi
[springTestServletAPI]: https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#mock-objects-servlet
[springTestWebReactive]: https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#mock-objects-web-reactive

<br/>

### Spring 일반 테스트 유틸리티
> org.springframework.test.util 패키지에 단위 및 통합 테스트를 사용하기 위한 몇가지 유틸리티가 포함되어 있음

- ReflectionTestUtils
  - 상수 변경
  - non pubilc 에 set, non public setter method
    - @Autowired, @Inject, @Resource에 대한 의존성 주입
    - ORM 프레임워크의 private, protected 필드 속성에 대한 setter 메소드 설정 등..
  - non public 설정 혹은 라이프 사이클 콜백 메소드
    - @PostConstruct 혹은 @PreDestory 메소드 설정 등..
- AopTestUtils: AOP 관련 유틸리티 메소드 모음

<br/>

### Spring MVC 테스트 유틸리티
> org.springframework.test.web 패키지에 MVC 테스트를 위한것이 포함 되어 있음. [Junit][siteJunit], [TestNG][siteTestNG], 기타 테스트 프레임워크와 같이 ModelAndView 객체를 테스트 할 수 있음

[siteJunit]: https://junit.org/junit5/ "Java 프로그래밍 언어의 테스트 프레임워크"
[siteTestNG]: https://testng.org/doc/ "Java 프로그래밍 언어의 테스트 프레임워크"

<br/>

### Spring JUnit 4 Testing Annotations
- @IfProfileValue
  - 특정 테스트 환경에서 사용 가능. ProfileValueSource의 Name이 Value와 일치 할때만 실행
- @ProfileValueSourceConfiguration
  - @IfProfileValue 가 Value를 획득 할때 @ProfileValueSourceConfiguration 에서 지정한 프로파일에서 값을 가져옴. 해당 어노테이션이 선언되어 있지 않는 경우 SystemProfileValueSource가 기본으로 사용
- @Timed
  - 메소드에 지정된 시간(밀리 초) 내에 실행이 완료 되야 함. 해당 시간이 지나게 되면 테스트에 실패하게 됨
- @Repeat
  - 테스트 메소드가 실행되는 횟수 지정

<br ?>

### @SpringBootTest vs @WebMvcTest
|@SpringBootTest|@WebMvcTest|
|------|---|
|통합테스트|단위테스트|
|운영과 동일한 환경에서 테스트|Mock 기반테스트. 실제 환경과 다를 수 있음|
|모든 Bean 의존성 주입됨|MockBean을 이용하여 컨트롤러 외에 Bean을 주입시켜야 됨|
|어플리케이션이 무거우면 느림|가볍고 빠르게 시작 가능|
