# Spring MVC의 사용

## Servlet

### 서블릿 환경 구성 및 서블릿 등록하기

``` java
@ServletComponentScan 
@SpringBootApplication
public class ServletApplication {

	public static void main(String[] args) {
		SpringApplication.run(ServletApplication.class, args);
	}

}
```
@ServletComponentScan 어노테이션은 서블릿을 자동으로 등록해줌

```java
@WebServlet(name = "helloServlet", urlPatterns = "/hello")
public class HelloServlet extends HttpServlet {

    @Override 
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException  {
        System.out.println("HelloServlet.service");
        System.out.println("request = " + request);
        System.out.println("response = " + response);

        String username = request.getParameter("username");
        System.out.println("username = " + username);

        response.setContentType("text/plain");
        response.setCharacterEncoding("utf-8");
        response.getWriter().write("hello " + username);
    }
}
```
1. HttpServlet : 등록하고자 하는 서블릿을 HttpServlet class를 상속하도록 하여 기본 동작들을 상속받음. 
2. @WebServlet : @WebServlet이라는 어노테이션은 이 클래스를 서블릿으로 등록하겠다는 의미이며, name 필드로 서블릿의 이름을 지정하고, urlPatterns 필드로 어떤 url로 요청이 들어올 때 생성할 서블릿인지를 지정가능
3. protected void service(HttpServletRequest request, HttpServletResponse response) : HTTP 요청을 통해 매핑된 URL이 호출되면 서블릿 컨테이너는 service() 메서드를 실행함. 이 때, client의 요청은 request 객체가 생성되면서 이 안에 담기고, 서버가 client에게 전송하는 응답 메세지는 response 객체에 담겨 전송됨
4. String username = request.getParameter("username") : request 객체의 getParameter("쿼리파라미터 필드이름") 메서드를 통해 쿼리파라미터를 가져올 수 있음
5. setContentType, setCharacterEncoding, getWriter().wirte() : response 객체의 해당 메서드들을 통해 Client에게 전송되는 응답 메세지의 contentType 필드, characterEncoding 필드, body 필드를 채워 넣을 수 있음

<img src="../../images/Spring MVC/Spring MVC의 사용/img1.PNG">

Spring Boot는 내장되어 있는 Tomcat Server를 생성하고, 이 Tomcat Server는 WAS이므로 helloServlet이라는 서블릿을 하나 생성함(서블릿 자체는 싱글톤으로 관리)

<img src="../../images/Spring MVC/Spring MVC의 사용/img2.PNG">

Client에게 HTTP 요청이 들어오면 request 객체와 response 객체가 생성되면서 URL 매핑 된 helloServlet이 호출됨. 이 서블릿이 종료될 때 response 객체가 client에게 응답으로 전송됨

> *참고*
</br>
webapp 경로에 index.html 파일을 두면, 루트 URL로 GET 요청 시 index.html 페이지가 열림

### HttpServletRequest - 기본 사용법
> Servlet은 Client에게 요청된 정보를 HttpServletRequest 객체에 담아 제공하여 개발자가 직접 request를 파싱하거나 분석하지 않아도 편리하게 각각의 필드 값들을 찾을 수 있도록 제공함

**<Start-line 정보>**
- request.getMethod() : method 종류를 반환(ex.GET, POST)
- request.getProtocol : protocol 정보 반환(ex.HTTP/1.1)
- request.getScheme() : scheme 정보 반환(ex.HTTP, HTTPS, FTP)
- request.getRequestURL() : URL 정보 반환
- request.getRequestURI() : URI 정보만 반환
- request.getQueryString() : queryData 정보를 반환
- request.isSecure() : https 사용 유무 반환

**<Header 정보>**
</br>
``` java
request.getHeaderNames().asIterator()
                .forEachRemaining(headerName -> System.out.println(headerName + ": " + headerName));
```
위의 코드를 통해 모든 header 정보들을 꺼낼 수 있음
</br>
*특정 헤더 필드만 꺼내고 싶으면, request.getHeader("Host")*

**<Header 편리한 조회>**
- request.getServerName() : Server 이름 반환
- request.getServerPort() : Server의 port 반환
- request.getLocales() : accept-language를 모두 반환
- request.getLocale() : accept-language를 하나만 반환(최우선되는 언어)
- request.getCookies() : client의 Cookie 값 반환
- request.getContentType() : content 타입 반환 (POST 요청 시 사용)
- request.getContentLength() : content 길이 반환 (POST 요청 시 사용)
- request.getCharacterEncoding() : 인코딩 방식 반환 

**<기타 정보>**
- request.getRemoteHose()
- request.getRemoteAddr()
- request.getLocalName()
- request.getLocalAddr()
- request.getLocalPort()

### HTTP 요청 데이터
> HTTP 요청 데이터를 통해 Client에서 Server로 데이터를 전달하는 방법이 크게 3가지가 존재함

- GET - 쿼리 파라미터
    - /url?username=hello&age=20
    - 메시지 바디 없이, URL의 쿼리 파라미터에 데이터를 포함해서 전달
    - ex.검색, 필터, 페이징 등에서 많이 사용
- POST - HTML Form
    - HTML 파일에서 Form 태그를 사용하여 Server로 데이터 전달
    - 메시지 바디에 쿼리 파라미터 형식으로 전달 username=hello&age=20
    -content-type 필드에는 메시지 바디에 들어가는 데이터의 형식을 알려줌    
<img src="../../images/Spring MVC/Spring MVC의 사용/img3.PNG">

- HTTP message body에 데이터를 직접 담아서 요청
    - HTTP API에서 주로 사용
    - JSON, XML, TEXT 형식으로 전달 가능하지만 주로 JSON
    - POST, PUT, PATCH 메서드에서 사용 가능


**1. GET - 쿼리 파라미터**
> request 객체의 getParameterNames, getParameter 메서드를 사용하면 Query parameter 값들을 뽑아낼 수 있음

- getParameterNames : 모든 쿼리 파라미터의 필드 이름들을 반환함(iterator로 변환 후 사용 가능)
- getParameter : 파라미터의 필드 명을 매개값으로 전달하면 해당 필드의 value를 반환함

```java
request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> System.out.println(paramName + " = " + request.getParameter(paramName)));
```

*쿼리 파라미터의 필드명이 같은 복수의 파라미터 값이 존재하는 경우*
``` java
String[] usernames = request.getParameterValues("username");
```
getParamterValues 메서드를 통해 해당 필드의 모든 값들을 배열로 받아올 수 있음

**2. POST - HTML Form**
> HTML의 Form을 활용해서 client가 server에 데이터를 보내는 방법도 존재함. 이 방식의 경우 client 입장에서는 GET - Query Parameter 방식과 다르게 체감하지만, server 입장에서는 결과적으로 동일한 request를 받게 됨

POST의 HTML Form을 전송하면 웹 브라우저는 다음의 형식으로 HTTP 메세지를 만듬
- 요청 URL : http://localhost:8080/request-param
- content-type : application/x-www-form-urlencoded
- message body : username=hello&age=20

<mark>즉, server에게 도착하는 HTTP 메세지는 GET - Query Parameter 방식과 동일함</mark>
따라서, POST - HTML Form 방식에서도 Query Paramter에서 사용했던 것과 동일하게 request.getParamter() 메서드나 getParamterNames(), getParamterValues() 메서드를 사용할 수 있음

**3. HTTP 요청 데이터 - API 메세지 바디**
> HTTP message body에 데이터를 직접 담아서 client가 server에게 제공할 수 있음. 데이터 형식은 JSON, XML, TEXT 타입이 될 수 있는데 보통 JSON 형식으로 주고받음. POST, PUT, PATCH method에서 사용

1. message body 에 TEXT를 담는 경우

``` java
public void service(ServletRequest request, ServletResponse response) throws ServletException, IOException {
        ServletInputStream inputStream = request.getInputStream();
        String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);

        System.out.println("messageBody = " + messageBody);

}
```
request 안의 message body에 담긴 TEXT 형식은 request.getInputStream() 메서드를 통해서 뽑아낼 수 있음. 하지만, 이렇게 뽑은 데이터는 바이트스트림으로 나오기 때문에, String 형식으로 변환해주어야 함. 이 때는 Spring에서 지원하는 StreamUtils.copyToString() 메서드를 사용하면 쉽게 해결 가능

*content-type : text/plain*

2. message body 에 JSON을 담는 경우

``` java
public void service(ServletRequest request, ServletResponse response) throws ServletException, IOException {
        ServletInputStream inputStream = request.getInputStream();
        String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);

        System.out.println("messageBody = " + messageBody);

        HelloData helloData = objectMapper.readValue(messageBody, HelloData.class);

        System.out.println("helloData.username = " + helloData.getUsername());
        System.out.println("helloData.age = " + helloData.getAge());

}
```
JSON 형식으로 메세지가 오는 경우에도 똑같이 request.getInputStream() 메서드를 통해 body를 가져올 수 있음. 근데, 이렇게 뽑은 JSON을 문자열 형식으로 사용하는 것보다 객체 안에 담아서 사용하는 것이 훨씬 편리함

``` java
@Getter @Setter 
public class HelloData {
    private String username;
    private int age;
}
```
그래서 JSON 데이터를 담을 수 있는 클래스를 미리 만들어서 이 안에 담아낼 수 있음. 이 때, JSON을 객체로 변환시켜 주는 것이 Jackson 라이브러리의 ObjectMapper

### HttpServletResponse - 기본 사용법
> HttpServletResponse 객체는 Server가 response를 client에게 전송할 때 status-code, header, data 등의 귀찮은 설정들을 일일히 타이핑하지 않고 객체로 관리할 수 있도록 지원함

``` java
    //[status-line]
    response.setStatus(HttpServletResponse.SC_OK);

    //[response-headers]
    // response.setHeader("Content-Type", "text/plain;charset-utf-8");
    response.setHeader("Cache-Control", "no-cache, no-store, must-revalidate");
    response.setHeader("Pragma", "no-cache");
    response.setHeader("my-header", "hello");
```
HtpServletResponse 객체의 setHeader() 메서드를 사용해서 Header 각각의 필드들을 채울 수도 있고,

``` java
private void content(HttpServletResponse response) {
    response.setContentType("text/plain");
    response.setCharacterEncoding("utf-8");
}
```
``` java
private void cookie(HttpServletResponse response) {
    Cookie cookie = new Cookie("myCookie", "good");
    cookie.setMaxAge(600);
    response.addCookie(cookie);
}
```
``` java
private void redirect(HttpServletResponse response) throws IOException {
    // response.setStatus(HttpServletResponse.SC_FOUND);
    // response.setHeader("Location", "/basic/hello-form.html");

    response.sendRedirect("/basic/hello-form.html");
}
```
각각의 편의 메서드를 미리 만들어두고 servlet 안에서는 이 메서드들을 호출만 하는 형식으로 response를 만들 수 있음. 각각의 편의 메서드에서는 setContentType(), setCharacterEncoding(), addCookie(), sendRedirect() 메서드들을 사용해서 보다 편리하게 response 필드를 채워나갈 수 있음. 추가로 Cookie 객체를 생성해서 cookie도 편리하게 관리 가능

### HTTP 응답 데이터 - 단순 텍스트, HTML
> HTTP 응답 메세지는 주로 단순 텍스트 응답, HTML 응답, JSON 응답(HTTP API에서 사용) 이렇게 3가지의 경우가 존재함

1. 단순 텍스트 응답
``` java
PrintWriter writer = response.getWriter();
writer.println("ok");
```
writer.println() 안에 text를 담아서 텍스트 응답 가능

2. HTML 응답
``` java
response.setContentType("text/html");
response.setCharacterEncoding("utf-8");
PrintWriter writer = response.getWriter();
writer.println("<html>");
writer.println("<body>");
writer.println("    <div>안녕?</div>");
writer.println("</body>");
writer.println("</html>");
```
content-type을 text/html로 지정한 이후에 html 파일을 전달하면 HTML 응답 가능

3. JSON 응답
``` java
response.setContentType("application/json");
response.setCharacterEncoding("utf-8");
//JSON 데이터 하나 생성
HelloData helloData = new HelloData();
helloData.setUsername("kim");
helloData.setAge(20);

String result = objectMapper.writeValueAsString(helloData);
response.getWriter().write(result);
```
content-type을 application/json 으로 지정한 이후에 response.getWriter().write() 메서드 안에 json 데이터를 매개값으로 넣어주면 JSON 데이터를 response로 응답 가능


## Servlet, JSP, MVC 패턴
> 애플리케이션을 만들 때 Servlet을 사용할 때 발생하는 단점을 해결하고자 JSP가 생겨남. 하지만, JSP를 이용한 구현에도 여러 유지, 보수적인 문제가 발생하였기에 최종적으로 MVC 패턴을 사용하여 애플리케이션 개발을 구현해냄

### 공통적인 model 만들기
> Servlet을 이용하는 방식과 JSP를 이용하는 방식 모두 Member entity 와 Member Repository 같은 Model을 공통적으로 사용하기 때문에 Member entity 와 Member Repository를 만들어 놓자. 결국, servlet 과 jsp 방식은 client에게 보여지는 화면을 만드는 방식의 차이에 해당됨

<mark>주의할 점은 Member Repository 를 Singleton 모델로 만들어야 함. 즉, 생성자를 private 으로 설정하고 getInstance 메서드를 통해서만 얻어올 수 있도록 설계함</mark>

### Servlet으로 회원 관리 애플리케이션 만들기
> Servlet을 사용하여 회원 관리 애플리케이션을 구현할 때 발생하는 문제를 확인해보자

<회원 등록 폼>
``` java
@WebServlet(name = "memberFormServlet", urlPatterns = "/servlet/members/new-form")
public class MemberFormServlet extends HttpServlet {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        
        response.setContentType("text/html");
        response.setCharacterEncoding("utf-8");

        PrintWriter w = response.getWriter();
        w.write("<!DOCTYPE html>\n" +
                "<html>\n" +
                "<head>\n" +
                "   <meta charset=\"UTF-8\">\n" +
                "   <title>Title</title>\n" +
                "</head>\n" +
                "<body>\n" +
                "<form action=\"/servlet/members/save\" method=\"post\">\n" +
                "   username: <input type =\"text\" name=\"username\" />\n" +
                "   age:      <input type =\"text\" name=\"age\" />\n" +
                "   <button type=\"submit\">전송</button>\n" +
                "</form>\n" +
                "</body>\n" +
                "</html>\n");  
    }

}
```

<회원 저장>
``` java
@WebServlet(name = "memberSaveServlet", urlPatterns = "/servlet/members/save")
public class MemberSaveServlet extends HttpServlet{

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        response.setContentType("text/html");
        response.setCharacterEncoding("utf-8");
        PrintWriter w = response.getWriter();
        w.write("<html>\n" +
                "<head>\n" +
                "   <meta charset=\"UTF-8\">\n" +
                "</head>\n" +
                "<body>\n" +
                "성공\n" +
                "<ul>\n" +
                "   <li>id="+member.getId()+"</li>\n" +
                "   <li>username="+member.getUsername()+"</li>\n" +
                "   <li>age="+member.getAge()+"</li>\n" +
                "</ul>\n" +
                "<a href=\"/index.html\">메인</a>\n" +
                "</body>\n" +
                "</html>");
    }
}
```
form 태그 안에 적혀 들어오는 파라미터를 조회해서 Member 객체를 생성하고, Member 객체를 MemberRepository를 통해서 저장함. 그리고, Member 객체를 사용해서 결과 화면용 HTML을 동적으로 만들어서 응답함

<회원 목록>
``` java
@WebServlet(name = "memberListServlet", urlPatterns = "/servlet/members")
public class MemberListServlet extends HttpServlet{
    
    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        
        List<Member> members = memberRepository.findAll();

        response.setContentType("text/html");
        response.setCharacterEncoding("utf-8");

        PrintWriter w = response.getWriter();
        w.write("<html>");
        w.write("<head>");
        w.write(" <meta charset=\"UTF-8\">");
        w.write(" <title>Title</title>");
        w.write("</head>");
        w.write("<body>");
        w.write("<a href=\"/index.html\">메인</a>");
        w.write("<table>");
        w.write(" <thead>");
        w.write(" <th>id</th>");
        w.write(" <th>username</th>");
        w.write(" <th>age</th>");
        w.write(" </thead>");
        w.write(" <tbody>");

        for (Member member : members) {
            w.write(" <tr>");
            w.write(" <td>" + member.getId() + "</td>");
            w.write(" <td>" + member.getUsername() + "</td>");
            w.write(" <td>" + member.getAge() + "</td>");
            w.write(" </tr>");
        }

        w.write(" </tbody>");
        w.write("</table>");
        w.write("</body>");

    }

}
```
memberRepository.findAll() 메서드를 통해 모든 회원을 조회하고, 회원 목록을 for 루프를 통해서 동적으로 HTML을 만들어서 응답함

> 정리
> </br>
> 이렇게 Servlet 과 Java 코드 만으로 동적으로 원하는 HTML을 만들어서 응답할 수 있음. 어떤 회원이 가입을 했는 가에 따라 동적으로 목록을 생성해서 client에게 응답하는 것. 하지만, 코드에서 볼 수 있듯이 매우 복잡하고 비효율적임. Java 코드 안에서 문자열 형식으로 HTML 을 생성해서 응답하는 방식이 너무나도 비효율적이고, 유지 보수 측면에서 좋지 않음. 차라리 HTML 파일 안에서 Java 코드가 필요한 부분에만 부분적으로 Java 코드를 넣을 수 있다면 더욱 편리할 것 같음. 이것이 바로 템플릿 엔진이 나온 이유이고, 대표적으로 JSP, Thymleaf 등이 있음

### JSP로 회원 관리 애플리케이션 만들기
> 이번에는 템플릿 엔진(JSP)로 회원 관리 애플리케이션을 만들어서 Servlet으로 만들었을 때의 문제점을 해결해보자

<회원 등록 JSP>
```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
<form action="/jsp/members/save.jsp" method="post">
    username: <input type="text" name="username" />
    age: <input type="text" name="age" />
    <button type="submit">전송</button>
</form>
</body>
</html>
```
회원 등록 폼은 Servlet으로 만들었을 때와 거의 동일함. form 태그의 action 필드만 다른 주소로 리다이렉팅 되도록 수정

<회원 저장 JSP>
```html
<%@ page import="hello.servlet.domain.member.MemberRepository" %>
<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%
    //request, response 사용 가능
    MemberRepository memberRepository = MemberRepository.getInstance();

    String username = request.getParameter("username");
    int age = Integer.parseInt(request.getParameter("age"));

    Member member = new Member(username, age);
    memberRepository.save(member);
%>
<html>
<head>
    <title>Title</title>
</head>
<body>
성공
<ul>
    <li>id=<%=member.getId()%></li>
    <li>username=<%=member.getUsername()%></li>
    <li>age=<%=member.getAge()%></li>
</ul>
<a href="/index.html">메인</a>
</body>
</html>

```
JSP는 Java 코드를 그대로 다 사용할 수 있음. <% ~~ %> 안에는 Java 코드를 입력할 수 있고, <%= ~~ %> 안에는 Java 코드를 출력할 수 있음. 회원 저장 JSP를 보면 기본적으로 HTML 을 중심으로 하고, 중간중간 필요할 때마다 Java 코드를 사용하여 보다 편리함

<회원 목록 JSP>
```html
<%@ page import="hello.servlet.domain.member.MemberRepository" %>
<%@ page import="hello.servlet.domain.member.Member" %>
<%@ page import="java.util.List" %>
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%
    MemberRepository memberRepository = MemberRepository.getInstance();
    List<Member> members = memberRepository.findAll();
%>
<html>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<a href="/index.html">메인</a>
<table>
    <thead>
    <th>id</th>
    <th>username</th>
    <th>age</th>
    </thead>
    <tbody>
    <%
        for (Member member : members) {
            out.write("     <tr>");
            out.write("         <td>" + member.getId() + "</td>");
            out.write("         <td>" + member.getUsername() + "</td>");
            out.write("         <td>" + member.getAge() + "</td>");
        }
    %>
    </tbody>
</table>
</body>
</html>

```

> 정리
> </br>
> Servlet으로 개발할 때는 뷰(View)화면을 위한 HTML을 만드는 작업이 자바 코드에 섞여서 지저분하고 복잡했음. JSP를 사용한 덕에 뷰를 생성하는 HTML 작업을 깔끔하게 가져가고, 중간중간 동적으로 변경이 필요한 부분에만 Java 코드를 적용했음. 하지만 이 경우에도 몇가지 문제가 발생함. 예를들어 회원 저장 JSP를 보면, 코드의 상위 절반은 회원을 저장하기 위한 비즈니스 로직이고, 나머지 절반만 결과를 HTML로 보여주기 위한 뷰 영역임. 즉, Java코드, 데이터를 조회하는 Repository 등 다양한 코드가 모두 JSP에 노출되어 있어서, JSP가 너무 많은 역할을 하게 됨. 이 역시 유지 보수에 문제가 생김. <mark>비즈니스 로직은 Servlet처럼 다른 곳에서 처리하고, JSP 목적에 맞게 HTML 화면(View)를 그리는 일에만 집중하도록 발전한 것이 MVC 패턴</mark>


### MVC Pattern
> Servlet만 사용했을 때와 JSP만 사용했을 때의 단점들을 보완하고 장점들은 가져와서 Model, View, Controller 이렇게 3개의 덩어리로 각자의 역할을 분리하여 앱을 구현하는 패턴. MVC 패턴으로 나누지 않고 앞선 방식들을 사용할 경우의 가장 큰 문제는 변경의 <mark>라이프 사이클이 다르다는 것.</mark> 에를들어 UI를 수정하는 일과 비즈니스 로직을 수정하는 일은 각각 다르게 발생할 가능성이 매우 높고 서로에게 영향을 주지 않기에 이들을 따로 분리해서 개발하는 것이 유지 보수에 좋음

<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img4.png">

- Controller : HTTP 요청을 받아서 파라미터를 검증하고, 비즈니스 로직을 실행함. 그리고 View에 전달할 결과 데이터를 조회헤서 Model에 담아줌
- Model : View에 출력할 데이터를 담아둠. View가 필요한 데이터를 모두 Model에 담아서 전달해주는 덕분에 View는 비즈니스 로직이나 데이터 접근을 몰라도 되고, 화면을 렌더링 하는 일에 집중할 수 있음
- View : Model에 담겨있는 데이터를 사용해서 화면을 그리는 일에 집중함

> 참고 
> </br>
> Controller 안에 비즈니스 로직을 포함할 수 있지만, 이 경우 Controller가 너무 많은 일을 담당해야 하므로 일반적으로 비즈니스 로직은 Service라는 계층을 따로 만들어서 처리함. 그리고 Controller는 비즈니스 로직이 있는 Service를 호출하는 역할을 담당함

<회원 등록 폼 - Controller>
```java
@WebServlet(name = "mvcMemberSaveServlet", urlPatterns = "/servlet-mvc/members/save")
public class MvcMemberSaveServlet extends HttpServlet {

    MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        //Model에 데이터를 보관한다.
        request.setAttribute("member", member);

        String viewPath = "/WEB-INF/views/save-result.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);

    }
}
```
- HttpServletRequest를 Model로 사용함. request가 제공하는 setAttribute()를 사용하면 request 객체에 데이터를 보관해서 뷰에 전달할 수 있음. View는 request.getAttribute()를 사용해서 데이터를 꺼냄
- dispatcher.forward() 메서드는 다른 서블릿이나 JSP로 이동할 수 있는 기능임. 서버 내부에서 다시 호출이 발생하기에 response가 가고 url이 변경돼서 다시 request가 오는 redirecting과는 차이가 있음(forward 메서드는 서버 내부에서 일어나는 호출임)
- /WEB-INF 경로 안에 있는 JSP는 외부에서 직접 JSP를 호출할 수 없고, Controller를 통해서만 JSP를 호출할 수 있음. 즉, URL에서 직접 경로를 입력하여 JSP를 호출하는 것이 불가능함

<회원 저장 - View>
```html
<body>
성공
<ul>
    <li>id=${member.id}</li>
    <li>username=${member.username}</li>
    <li>age=${member.age}</li>
</ul>
<a href="/index.html" >메인</a>
</body>
```
<%= request.getAttribute("member") %>로 Model에 저장한 member 객체를 꺼낼 수 있지만, 너무 복잡해짐. JSP는 ${} 문법을 제공하는데, 이 문법을 사용하면 request의 attribute에 담긴 데이터를 편리하게 조회 가능

<회원 목록 조회 - View>
```html
<body>
<a href="/index.html">메인</a>
<table>
    <thead>
    <th>id</th>
    <th>username</th>
    <th>age</th>
    </thead>
    <tbody>
    <c:forEach var="item" items="${members}">
        <tr>
            <td>${item.id}</td>
            <td>${item.username}</td>
            <td>${item.age}</td>
        </tr>
    </c:forEach>
    </tbody>
</table>
</body>
```
역시나 여기서도 <% for ~~~~ %> 를 통해서 for문을 돌려 attribute에 저장된 members List 타입을 돌릴 수 있지만, 너무나도 번거롭기에 JSP에서는 forEach를 제공해서 for문과 동일한 결과를 얻을 수 있음

### MVC Pattern 한계

> MVC Pattern을 적용한 덕분에 Controller의 역할과 View를 렌더링 하는 역할을 명확하게 구분했음. 하지만 Controller는 딱봐도 중복이 많고, 필요하지 않는 코드들도 많이 보임. 예를들어, dispatcher에서 forward 메서드를 호출하는 부분이나, ViewPath 변수에 담긴 경로도 계속해서 반복됨. <mark>이러한 반복 때문에 viewpath 변수의 경로가 변경되는 등의 변화를 공통처리하기 어려워지는 한계 발생</mark>

> 이를 해결하는 방법이 Controller를 호출하기 전에 공통 기능들을 먼저 처리하는 소위 수문장 역할을 하는 기능이 필요함. Front Controller Pattern을 도입하여 공통 기능들을 먼저 처리한 이후에 Controller를 호출하여 문제 해결 가능


> 참고 : @WebServlet 어노테이션을 붙인 class는 누가 언제 생성할까?
> </br>
> @WebServlet을 붙여주면 서블릿 컨테이너(Tomcat)이 생성하고 관리하는데, 서버가 처음 실행될 때 Tomcat이 @WebServlet 어노테이션이 붙은 모든 클래스를 스캔해서 url과 매핑해놓음. 그 이후에 해당 url로 요청이 들어오면 매핑된 class를 생성하고 init()을 한 번 호출함. 이후 요청부터는 이미 만들어둔 객체의 service()만 호출함. server가 종료 시 destroy()를 호출하여 해당 객체가 사라짐. 이를 servlet의 생명주기라고 함. 기본적으로 Tomcat은 @WebServlet을 scan 하지만, Spring에 내장되어 있는 내장 Tomcat은 자동으로 scan하지 않기 때문에 메인 클래스에 @ServletComponentScan이라는 어노테이션을 붙여 scan하도록 한 것. 또 중요한 것은 이 모든 servlet은 싱글톤 패턴으로 관리된다는 것


## MVC 프레임워크 만들기
> MVC 패턴에서 언급된 불필요한 반복의 문제점들을 FrontController를 도입하면 해결할 수 있는데, 이를 FrontController Pattern 이라고 함. 기존의 MVC 패턴은 url 마다 각각의 Controller를 직접 매핑하여 해당 Controller에서 비즈니스 로직 처리 및 view로 연결을 해주는 방식이었다면, FrontController 패턴은 FrontController 라는 하나의 Controller를 먼저 거쳐서 해당 Controller가 URL에 적합한 Controller에 매핑해주는 방식

### FrontController 도입 - V1
> 기본적으로 모든 요청들이 FrontController를 거쳐서 적절한 Controller에 도달하도록 매핑해주는 역할의 FrontController를 도입해보자

<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img5.png">

``` java
@WebServlet(name = "frontControllerServletV1", urlPatterns = "/front-controller/v1/*")
public class FrontControllerServletV1 extends HttpServlet {

    private Map<String, ControllerV1> controllerMap = new HashMap<>();

    public FrontControllerServletV1() {
        controllerMap.put("/front-controller/v1/members/new-form", new MemberFormControllerV1());
        controllerMap.put("/front-controller/v1/members/save", new MemberSaveControllerV1());
        controllerMap.put("/front-controller/v1/members", new MemberListControllerV1());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String requestURI = request.getRequestURI();

        ControllerV1 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        controller.process(request, response);
    }
}
```
HashMap으로 URL 정보들과 적절한 Controller가 매핑된 Map을 만들어 놓고, 들어온 request의 URL 정보를 확인하여 매핑해주고, 해당 Controller의 process 메서드를 호출함. 

``` java
public class MemberListControllerV1 implements ControllerV1 {

    MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    public void process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        List<Member> members = memberRepository.findAll();

        request.setAttribute("members", members);

        String viewPath = "/WEB-INF/views/members.jsp";
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);

    }
}
```
각각의 Controller는 이런 모습을 가지는데, process라는 메서드 안에서 필요한 비즈니스 로직을 실행하고, 적절한 view의 JSP로 forward 시켜줌

> 참고 : client의 모든 request가 우선 FrontController에 도달하도록 하는 방법은 urlPattern 필드에 * 를 작성하는 것. *는 모든 url을 의미함


### View 분리 - V2
> V1 방식의 경우 FrontController를 도입하긴 했지만 JSP로 forward 하는 과정에서 반복되는 코드가 역시 발생한다는 문제점이 생김. 그래서 이번에는 비즈니스 로직을 처리하는 Controller에서 직접 View를 랜더링 해주는 것이 아니라, View를 랜더링 해주는 부분만 따로 모듈화를 하여 반복을 줄일 수 있음

<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img6.png">

<FrontController 코드>
```java
@WebServlet(name = "frontControllerServletV2", urlPatterns = "/front-controller/v2/*")
public class FrontControllerServletV2 extends HttpServlet {

    private Map<String, ControllerV2> controllerMap = new HashMap<>();

    public FrontControllerServletV2() {
        controllerMap.put("/front-controller/v2/members/new-form", new MemberFormControllerV2());
        controllerMap.put("/front-controller/v2/members/save", new MemberSaveControllerV2());
        controllerMap.put("/front-controller/v2/members", new MemberListControllerV2());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String requestURI = request.getRequestURI();
        ControllerV2 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }
        MyView view = controller.process(request, response);
        view.render(request, response);

    }
}
```

<Controller 코드>
```java
public class MemberListControllerV2 implements ControllerV2 {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    public MyView process(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        List<Member> members = memberRepository.findAll();
        request.setAttribute("members", members);
        return new MyView("/WEB-INF/views/members.jsp");
    }

}
```

각각의 Controller는 적절한 ViewPath를 가진 View 객체를 반환만 해줌. 그럼 이 View객체를 FrontController에서 받아서 render메서드를 호출하여 해당 JSP로 forward 시켜줌

<View 코드>
```java
public class MyView  {
    private String viewPath;

    public MyView(String viewPath) {
        this.viewPath = viewPath;
    }

    public void render(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }
}
```

### Model 추가 - V3
> V2에서 각각의 Controller를 보면 굳이 request 와 response 객체를 파라미터로 넘겨주지 않아도 되는 것 같음. 그래서 V3에서는 Controller에 request 와 response 객체를 넘겨주지 않음으로써 Controller가 서블릿 기술로부터 독립적으로 만들어 단순하고 테스트가 용이하도록 할 수 있음

> 기존에는 request.setAttribute() 메서드를 Model로써 이용해왔는데, 이제는 request 객체를 Controller에 넘겨주지 않으므로 별도의 Model 역할을 할 객체가 필요함. 또한, 기존에는 viewPath를 작성할 때 물리경로를 모두 작성하다 보니 겹치는 경로를 계속 반복하는 현상이 발생했음. 이를 해결하기 위해 viewResolver를 도입하여 논리주소만 넘겨주어도 viewResolver가 물리주소를 반환하도록 설계함

<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img7.png">

<FrontController 코드>
```java
public class FrontControllerServletV3 extends HttpServlet {

    private Map<String, ControllerV3> controllerMap = new HashMap<>();

    private FrontControllerServletV3() {
        controllerMap.put("/front-controller/v3/members/new-form", new MemberFormControllerV3());
        controllerMap.put("/front-controller/v3/members/save", new MemberSaveControllerV3());
        controllerMap.put("/front-controller/v3/members", new MemberListControllerV3());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        String requestURI = request.getRequestURI();
        ControllerV3 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
        }

        Map<String, String> paramMap = createParamMap(request);

        ModelView mv = controller.process(paramMap);
        String viewName = mv.getViewName();

        MyView view = viewResolver(viewName);
        view.render(mv.getModel(), request, response);


    }

    private MyView viewResolver(String viewName) {
        return new MyView("/WEB-INF/views/" + viewName + ".jsp");
    }

    private Map<String, String> createParamMap(HttpServletRequest request) {
        Map<String, String> paramMap = new HashMap<>();
        request.getParameterNames().asIterator()
                .forEachRemaining(paramName -> paramMap.put(paramName, request.getParameter(paramName)));
        return paramMap;
    }
}
```
- 각각의 Controller에 request 객체를 넘겨주는 것이 아니라 별도의 paramMap이라는 Map 변수를 만들어 해당 Map 변수 안에 parameter 정보들을 포함한 후 controller에 넘겨줌
- 각각의 Controller는 view의 논리주소와 view에 전달해 줄 parameter가 담긴 Model 객체를 반환함
- viewResolver라는 메서드는 논리주소를 물리주소로 변환 후 MyView 객체를 반환함
- 이렇게 최종적으로 반환된 myView 객체의 render 메서드를 호출하여 View 파일을 렌더링 함. 이 때, JSP는 항상 request 객체 내의 Attribute를 통해서만 작동하므로, 각각의 Controller에서 넘겨준 Model 객체 내에 들어있는 parameter 정보들을 request의 Attribute 안에 다시 넣어주어야 함

<Controller 코드>
```java
public class MemberSaveControllerV3 implements ControllerV3 {

    private MemberRepository memberRepository = MemberRepository.getInstance();

    @Override
    public ModelView process(Map<String, String> paramMap) {

        String username = paramMap.get("username");
        int age = Integer.parseInt(paramMap.get("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        ModelView mv = new ModelView("save-result");
        mv.getModel().put("member", member);
        return mv;
    }
}
```
- Controller는 request, response 객체 없이 FrontController로부터 전달받은 별도의 paramMap 변수만 이용하여 비즈니스 로직을 처리하고, viewPath의 논리주소와 View에 전달할 파라미터 정보들을 Model 객체에 넣어서 해당 Model 객체를 반환함

<MyView 코드>
```java
public class MyView  {
    private String viewPath;

    public MyView(String viewPath) {
        this.viewPath = viewPath;
    }

    public void render(Map<String, Object> model, HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        modelToRequestAttribute(model, request);
        RequestDispatcher dispatcher = request.getRequestDispatcher(viewPath);
        dispatcher.forward(request, response);
    }

    private void modelToRequestAttribute(Map<String, Object> model, HttpServletRequest request) {
        model.forEach((key, value) -> request.setAttribute(key, value));
    }
}
```
- 기존 MyView 코드와 달리 이제는 MyView 객체 안에서 Model 객체로 전달 된 파라미터들을 다시 request 객체의 Attribute에 변환해서 넣어줘야 됨. 이를 modelToRequestAttribute 메서드에서 실행함
- 그리고 전달받은 viewPath 경로에 있는 JSP 파일을 forward하여 View 파일을 렌더링 해줌

### 단순하고 실용적인 컨트롤러 - V4
> Controller가 FrontController에게 model과 viewPath를 반환할 때 modelView라는 새로운 객체를 생성해서 그 안에 넣어서 전달하는 것보다, FrontController가 하나의 model 객체를 파라미터로 전달해주면 그 안에 put 함수를 통해 데이터들을 넣어주고, return해주는 값은 viewPath인 문자열 하나면 충분함

<FrontController 코드>
```java
@Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        String requestURI = request.getRequestURI();

        ControllerV4 controller = controllerMap.get(requestURI);
        if (controller == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        Map<String, String> paramMap = createParamMap(request);
        Map<String, Object> model = new HashMap<>();

        String viewName = controller.process(paramMap, model);

        MyView view = viewResolver(viewName);

        view.render(model, request, response);
        
    }
```
- controller의 process 메서드를 호출할 때, 기존에 만들어 둔 model 객체를 파라미터로 전달하면서 호출함
- view의 render 메서드를 호출할 때에도, 기존에 전달하던 modelView 객체가 아닌, model 객체만 전달해주면 됨

<Controller 코드>
```java
@Override
    public String process(Map<String, String> paramMap, Map<String, Object> model) {

        String username = paramMap.get("username");
        int age = Integer.parseInt(paramMap.get("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        model.put("member", member);
        return "save-result";
    }
```
- JSP에 전달해야 되는 데이터들은 파라미터로 받은 model 객체에 넣어서 전달함
- return값은 오로지 viewPath인 문자열 값만 반환함

### 유연한 컨트롤러 - V5
> V3도 사용하고 싶고, V4도 사용하고 싶은 경우가 존재함. 즉, Controller를 어떤 방식으로 설계하는지는 각각의 상황에 따라 다르고 하나의 어플리케이션 안에서도 여러 타입의 Controller를 사용해야 되는 경우가 존재할 수 있음. 이러한 경우를 위해 Adapter를 만들어서, 어떤 Controller를 사용하는 지 관계없이 Adapter를 거쳐서 Controller를 호출해줌으로써 해당 Controller를 호출할 수 있는 Adapter만 있으면 어떠한 Controller든지 다 사용할 수 있도록 해보자.

<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img8.png">

<Adapter 인터페이스 코드>
```java
public interface MyHandlerAdapter {

    boolean supports(Object handler);

    ModelView handle(HttpServletRequest request, HttpServletResponse response, Object handler) throws ServletException, IOException;
}
```
- supports 메서드에서는 파라미터로 전달 된 handler(Controller)가 이 Adapter에서 지원하는 handler인 지를 판별해서 boolean 타입으로 반환함
- hadnle 메서드에서는 파라미터로 전달 된 handler를 호출해줌. 즉, Adapter에서 Controller를 호출해줌으로써 해당 Controller에서 필요로 하는 파라미터 타입이나, 절차들을 adapter가 조절해서 호출해줄 수 있음

<V4HandlerAdapter 구현체 코드>
```java
public class ControllerV4HandlerAdapter implements MyHandlerAdapter {
    @Override
    public boolean supports(Object handler) {
        return (handler instanceof ControllerV4);
    }

    @Override
    public ModelView handle(HttpServletRequest request, HttpServletResponse response, Object handler) throws ServletException, IOException {
        ControllerV4 controller = (ControllerV4) handler;

        Map<String, String> paramMap = createParamMap(request);
        Map<String, Object> model = new HashMap<>();

        String viewName = controller.process(paramMap, model);

        ModelView mv = new ModelView(viewName);
        mv.setModel(model);

        return mv;

    }

    private Map<String, String> createParamMap(HttpServletRequest request) {
        Map<String, String> paramMap = new HashMap<>();
        request.getParameterNames().asIterator()
                .forEachRemaining((paramName) -> paramMap.put(paramName, request.getParameter(paramName)));
        return paramMap;
    }
}
```
- supports 메서드에서는 handler가 ControllerV4 타입인 지를 검사해서 참, 거짓을 반환함. 즉, 이 adapter가 파라미터로 전달 된 handler를 호출해줄 수 있는 adapter인 지를 판단하는 것
- handle 메서드에서는 파라미터로 전달 된 controller(handler)를 호출해 줌(정확히는 controller의 process 메서드를 호출함)
- V4 버전의 Controller에서 필요로 하는 paramMap 이나 model 과 같은 파라미터들을 이 adapter에서 미리 만들어주고, 적절한 과정으로 V4 버전의 Controller를 호출해주고, 해당 Controller에서 반환한 값을 ModelView로 변환해서 FrontController에 넘겨줌
- 이처럼 V4Adapter는 V4 버전의 Controller가 실행될 수 있도록 잘 만져주는 역할을 수행함

<FrontController 코드>
```java
@WebServlet(name = "frontControllerServletV5", urlPatterns = "/front-controller/v5/*")
public class FrontControllerServletV5 extends HttpServlet {

    private final Map<String, Object> handlerMappingMap = new HashMap<>();
    private final List<MyHandlerAdapter> handlerAdapters = new ArrayList<>();

    public FrontControllerServletV5() {
        initHandlerMappingMap();
        initHandlerAdapters();
    }


    private void initHandlerMappingMap() {
        handlerMappingMap.put("/front-controller/v5/v3/members/new-form", new MemberFormControllerV3());
        handlerMappingMap.put("/front-controller/v5/v3/members/save", new MemberSaveControllerV3());
        handlerMappingMap.put("/front-controller/v5/v3/members", new MemberListControllerV3());

        handlerMappingMap.put("/front-controller/v5/v4/members/new-form", new MemberFormControllerV4());
        handlerMappingMap.put("/front-controller/v5/v4/members/save", new MemberSaveControllerV4());
        handlerMappingMap.put("/front-controller/v5/v4/members", new MemberListControllerV4());
    }

    private void initHandlerAdapters() {
        handlerAdapters.add(new ControllerV3HandlerAdapter());
        handlerAdapters.add(new ControllerV4HandlerAdapter());
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        Object handler = getHandler(request);
        if (handler == null) {
            response.setStatus(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        MyHandlerAdapter adapter = getHandlerAdapter(handler);

        ModelView mv = adapter.handle(request, response, handler);

        String viewName = mv.getViewName();
        MyView view = viewResolver(viewName);

        view.render(mv.getModel(), request, response);

    }

    private MyHandlerAdapter getHandlerAdapter(Object handler) {
        for (MyHandlerAdapter adapter : handlerAdapters) {
            if(adapter.supports(handler)) {
                return adapter;
            }
        }
        throw new IllegalArgumentException("handler adapter를 찾을 수 없습니다. handler=" + handler);
    }

    private Object getHandler(HttpServletRequest request) {
        String requestURI = request.getRequestURI();
        return handlerMappingMap.get(requestURI);
    }

    private MyView viewResolver(String viewName) {
        return new MyView("/WEB-INF/views/" + viewName + ".jsp");
    }
}
```
- FrontControllerServletV5 생성자에서 init 메서드들을 호출함. handlerMappingMap에는 특정 URI로 request 요청이 올 때 이를 처리하는 Controller가 어떤 것인지를 매핑해놓음. handlerAdapters에는 지금까지 만들어둔 adapter들을 다 넣어놓음
- 먼저, getHandler() 메서드에서는 URI를 가져와서 이 URI를 처리하는 Controller를 찾음
- getHandlerAdapter() 메서드에서는 현재 URI를 처리한다고 가져온 Controller가 어떤 Adapter를 사용해야되는 지, 이 Controller에 알맞는 Adapter를 찾아서 반환해줌
- 이렇게 찾아온 Adapter에 호출해야되는 Controller를 넣어서 handle() 메서드를 호출하면 이 Adapter가 알아서 적절히 변환해서 이 버전에 맞는 깔로 Controller를 잘 호출해주고 필요로 하는 반환값으로 변환해서 반환까지 해줌


## Spring MVC 
> 지금까지 여러 단계를 거쳐 구조화해 온 MVC 패턴을 편리하게 구현한 것이 결국 Spring MVC. 이 역시, 우리가 유연한 컨트롤러 V5에서 구조화 했던 구조와 동일하게 여러 Controller와 이를 지원해 줄 Adapter가 있고, FrontController가 중간에서 mapping하여 사용함

### Spring MVC 전체 구조
<img src="../../images/Spring%20MVC/Spring%20MVC의%20사용/img9.png">

<직접 설계한 MVC 패턴과 Spring MVC 간의 용어 변경>
- FrontController -> DispatcherServlet
- handlerMappingMap -> HandlerMapping
- MyHandlerAdapter -> HandlerAdapter
- ModelView -> ModelAndView
- viewResolver -> ViewResolver
- MyView -> View

> 직접 설계한 MVC 패턴에서 FrontController의 역할을 Spring MVC에서는 DispatcherServlet이 수행을 하는데, 기본적으로는 모든 경로("/")에 대해서 DispatcherServlet의 doDispatch() 메서드가 호출됨

```java
protected void doDispatch(HttpServletRequest request, HttpServletResponse
response) throws Exception {
HttpServletRequest processedRequest = request;
HandlerExecutionChain mappedHandler = null;
ModelAndView mv = null;
// 1. 핸들러 조회
mappedHandler = getHandler(processedRequest);
if (mappedHandler == null) {
noHandlerFound(processedRequest, response);
return;
}
// 2. 핸들러 어댑터 조회 - 핸들러를 처리할 수 있는 어댑터
HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
// 3. 핸들러 어댑터 실행 -> 4. 핸들러 어댑터를 통해 핸들러 실행 -> 5. ModelAndView 반환
mv = ha.handle(processedRequest, response, mappedHandler.getHandler());
processDispatchResult(processedRequest, response, mappedHandler, mv,
dispatchException);
}
private void processDispatchResult(HttpServletRequest request,
HttpServletResponse response, HandlerExecutionChain mappedHandler, ModelAndView
mv, Exception exception) throws Exception {
// 뷰 렌더링 호출
render(mv, request, response);
}
protected void render(ModelAndView mv, HttpServletRequest request,
HttpServletResponse response) throws Exception {
View view;
String viewName = mv.getViewName();
// 6. 뷰 리졸버를 통해서 뷰 찾기, 7. View 반환
view = resolveViewName(viewName, mv.getModelInternal(), locale, request);
// 8. 뷰 렌더링
view.render(mv.getModelInternal(), request, response);
}
```
<mark>결국 DispatcherServlet에서도 FrontController와 동일하게 특정 URI에 대한 Controller를 찾고(Mapping하고), 이를 호출할 수 있는 Adapter를 찾고, Adapter를 통해 Controller를 호출하면 ModelAndView가 호출됨. ModelAndView에서는 ViewPath의 논리주소만 있으므로 ViewResolver를 통해 물리주소를 얻어내고, 최종적으로 View를 랜더링함</mark>

> Spring MVC는 우리가 설계했던 V5 구조와 동일하게 유연하게 확장 가능한 구조를 가지고 있으므로, 어떤 형식의 Controller를 사용하던 Adapter만 등록을 해주면 바로 사용이 가능함

### Spring MVC의 사용

1. Controller를 Bean으로 등록해서 HandlerMapping에 등록하면, 해당 URI로 요청이 들어올 때 Spring의 DispatcherServlet이 이 Controller를 호출해 줌(Adapter를 통해서)
- Controller의 class 선언 레벨에서 @Controller 애노테이션을 붙이면, 해당 애노테이션 내부에 있는 @Component 애노테이션 덕분에 자동으로 Bean 등록이 됨
- 해당 Controller 내부의 메서드 선언 레벨에서 @RequestMapping 애노테이션을 통해 어떤 URI로 요청이 들어올 때 이 메서드를 호출할 건지를 결정함
> Controller의 메서드가 쿼리 파라미터 등과 같은 특정 파라미터를 요구하는 경우에는 어떻게 처리할 수 있는가? 
> </br>
> 쿼리 파라미터 값을 그대로 받는 경우에는 ```public process(@RequestParam username)``` 처럼 @RequestParam 애노테이션을 사용하여 쉽게 주입받을 수 있고, 만약, 여러 파라미터를 객체로 한번에 주입받고 싶은 경우에는 ```public process(@ModelAttribute Member member)``` 처럼 그냥 한 번에 객체로 주입받을 수도 있음.
> </br>
> Spring이 내가 직접 만든 Member라는 클래스를 어떻게 알고 그 형식에 맞게 주입을 해줄 수 있는가?
> </br>
> 리플렉션을 통해 메서드의 파라미터 형식을 미리 파악하고, 해당 클래스의 생성자로 객체를 생성한 후 setter 메서드를 통해 같은 이름으로 객체를 채워서 파라미터로 전달해주는 원리
> </br>
> 이외에도 다양한 애노테이션을 통해 JSON 형식으로 파라미터를 전달받거나 하는 등의 주입방식이 존재함

2. Controller는 Model을 반환해줌
- Controller에서 비즈니스 로직들을 처리한 이후에 DispatcherServlet에게 viewPath 와 JSP에 전달할 데이터를 반환해줘야 됨
- 여러 방식이 존재하는데, 가장 기본적인 방식은 ModelAndView라는 Spring에서 사용하는 Model을 해당 Controller에서 생성한 이후에 ModelAndView 객체에 viewPath 와 JSP에 전달할 Object를 담아서 해당 ModelAndView 객체를 반환해주는 것이 기본
- ```ModelAndView("save-result")``` 처럼 생성자 파라미터로 viewPath를 전달하고
- ```mv.addObject("members", members)``` 처럼 addObject 메서드를 사용해서 Object를 담을 수 있음
- 사실 굳이 ModelAndView를 반환하지 않고, viewPath만 문자열 형식으로 반환하거나, 아무 것도 반환하지 않거나, 나만의 클래스를 반환해도 Adapter가 알아서 최대한 데이터나 viewPath를 추출해올 수도 있음

> 반환하는 타입이 다른데 어떻게 그에 맞춰서 처리가 되는가?
> </br>
> Adapter 내부의 ReturnValueHandler가 반환 타입이 String인지, ModelAndView인지, 다른 객체인지 등에 맞춰서 처리를 해줌. 하지만 웬만하면 ModelAndView 객체를 생성해서 그 안에 담고 반환해주는 방식이 추천됨

> ViewResolver
> </br>
> Controller에서 viewPath를 반환해줄 때 view의 논리주소를 반환해주는 경우에는 이를 물리주소로 변환해줘야 하는데, 어떤 패턴으로 물리주소로 변환할지를 미리 작성해줘야 됨. application.properties 내부에 ```spring.mvc.view.prefix=/WEB-INF/views/``` ```spring.mvc.view.suffix=.jsp``` 이런식으로 패턴을 미리 알려주면 처리 가능

<SpringMemberSaveController 코드>
```java
@Controller
public class SpringMemberSaveControllerV1 {

    MemberRepository memberRepository = MemberRepository.getInstance();

    @RequestMapping("/springmvc/v1/members/save")
    public ModelAndView process(HttpServletRequest request, HttpServletResponse response) {

        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        ModelAndView mv = new ModelAndView("save-result");
        mv.addObject("member", member);

        return mv;

    }
}
```

### Spring MVC 통합 및 실무방식
> @RequestMapping 애노테이션은 메서드 단위로 등록이 가능하기 때문에, 일반적으로는 하나의 Controller 안에서 여러 개의 메서드를 만들어두고 각각의 메서드마다 @RequestMapping 애노테이션을 붙여 메서드를 mapping 해줌

<통합 Controller 코드>
```java
@Controller
@RequestMapping("/springmvc/v2/members")
public class SpringMemberControllerV2 {

    MemberRepository memberRepository = MemberRepository.getInstance();

    @RequestMapping("/new-form")
    public ModelAndView newForm() {
        return new ModelAndView("new-form");
    }

    @RequestMapping("/save")
    public ModelAndView save(HttpServletRequest request, HttpServletResponse response) {
        String username = request.getParameter("username");
        int age = Integer.parseInt(request.getParameter("age"));

        Member member = new Member(username, age);
        memberRepository.save(member);

        ModelAndView mv = new ModelAndView("save-result");
        mv.addObject("member", member);

        return mv;
    }

    @RequestMapping
    public ModelAndView members() {
        List<Member> members = memberRepository.findAll();

        ModelAndView mv = new ModelAndView("members");
        mv.addObject("members", members);

        return mv;
    }
}
```
- 여러 개의 메서드마다 @RequestMapping 애노테이션으로 각각의 URL마다 다른 메서드를 mapping 해줄 수 있음
- 각각의 메서드마다 중복되는 URL 일부는 Controller 클래스 레벨에서 @RequestMapping("/springmvc/v2/members")를 작성해서 중복을 제거할 수 있음

> 위의 방법은 편리해보이지만 앞서 우리가 직접 제작한 MVC 모델의 v3 버전이랑 비슷하게 각각의 메서드마다 ModelAndView를 직접 생성해서 반환해준다는 단점이 있음. 그래서 일반적으로 실무에서는 MVC 모델의 v4 버전처럼 파라미터로 model 객체를 넘겨주고, 그 객체 안에 필요한 데이터를 담기만 하고, return은 viewname만 반환해주는 방식을 사용함

```java
@Controller
@RequestMapping("/springmvc/v3/members")
public class SpringMemberControllerV3 {

    MemberRepository memberRepository = MemberRepository.getInstance();

//    @RequestMapping(value = "/new-form", method = RequestMethod.GET)
    @GetMapping("/new-form")
    public String newForm() {
        return "new-form";
    }

//    @RequestMapping(value = "/save", method = RequestMethod.POST)
    @PostMapping("/save")
    public String save(
            @RequestParam("username") String username,
            @RequestParam("age") int age,
            Model model) {

        Member member = new Member(username, age);
        memberRepository.save(member);

        model.addAttribute("member", member);
        return "save-result";
    }

//    @RequestMapping(method = RequestMethod.GET)
    @GetMapping
    public String members(Model model) {

        List<Member> members = memberRepository.findAll();

        model.addAttribute("members", members);
        return "members";

    }
}
```
- 메서드들 모두 String 형식의 viewname만 반환을 해주고, JSP에 전달할 데이터는 파라미터로 전달된 Model model 객체 안에 넣어줌
- 최종적으로는 Adapter가 model 안의 값들과, viewname을 ModelAndView에 넣어서 dispatcherServlet에 전달해줌
- 어떤 타입으로 return 하는 지에 따라 Adapter 안에서 처리하는 주체가 달라짐
- Spring에서는 쿼리파라미터를 직접 꺼내서 1대1로 매칭해서 메서드의 파라미터로 전달해주는 기능이 존재하고, @RequestParam 애노테이션으로 그 기능을 사용할 수 있음
- Client의 요청의 METHOD에 따라 호출하는 메서드를 구분할 수 있는데, @RequestMapping 애노테이션의 method 필드 안에 method타입을 넣어줌으로써 구분 가능함
- @RequestMapping(value = "/save", method = RequestMethod.POST) 와 @PostMapping("/save") 는 정확히 동일한 코드


## Spring MVC - 기본 기능
> Spring MVC에서 지원하는 기능들을 하나씩 살펴보자

### 참고 - logging 알아보기
> 실무에서는 디버깅을 하거나 코드 확인 등을 할 때 system.out.println()을 사용하지 않음. logging 라이브러리를 사용해서 출력을 하는데, Spring은 기본적으로 SLF4J, Logback 라이브러리를 포함함

```java
@RestController
public class LogTestController {
    
    private final Logger log = LoggerFactory.getLogger(getClass());

    @RequestMapping("/log-test")
    public String logTest() {
        String name = "Spring";
        System.out.println("name = " + name);

        log.trace("trace log={}", name);
        log.debug("debug log={}", name);
        log.info("info log={}", name);
        log.warn("warn log={}", name);
        log.error("error log={}", name);

        return "ok";
    }
}
```
- Logger log = LoggerFactory.getLogger(getClass()) 을 통해 log를 미리 선언해둠
- log.trace(), log.debug(), log.info() ... log 각각의 타입을 바꿔서 로그를 출력할 수 있음

> <logging의 장점>
> - 단순히 문자를 출력하는 것을 넘어서 시간, 로그레벨, 프로세스ID, 쓰레드 명, 클래스 명 등을 같이 알려줌
> - 출력되는 로그의 레벨을 조정할 수 있어서 개발 서버에서는 debug 레벨 이상으로 출력하고, 운영 서버에서는 info 레벨 이상으로만 출력하도록 차등을 줄 수 있음
> - LEVEL: `TRACE > DEBUG > INFO > WARN > ERROR`
> - 콘솔에만 출력하는 것을 넘어서 특정 파일에 기록하는 등의 추가 기능을 지원함
> - 성능도 일반 System.out보다 몇배는 더 좋음

<로그 레벨 설정>
<application.properties>
```
logging.level.root=info
#hello.springmvc 패키지와 그 하위 로그 레벨 설정
logging.level.hello.springmvc=debug
```
- 어느 레벨 이상으로만 로그를 보여줄 지를 미리 설정할 수 있음

> **올바른 로그 사용법**
> </br>
> `log.debug("data="+data)`
> 로그 출력 레벨을 info로 설정해도 해당 코드에 있는 "data="+data가 실제 실행이 되어 버림. 결과적으로 문자 더하기 연산이 발생함.
> </br>
> `log.debug("data={}", data)`
> 로그 출력 레벨을 info로 설정하면 아무일도 발생하지 않음. 따라서 앞과 같은 의미없는 연산이 발생하지 않음.


### 요청 매핑

1.
```java
@RestController
public class MappingController {

    private Logger log = LoggerFactory.getLogger(getClass());
```
- @RestController : 일반적으로 사용하는 @Controller는 핸들러에서 문자열을 return하면 해당 문자열을 viewPath로 인식하지만, @RestController의 핸들러에서는 return된 문자열을 http body에 넣어서 그대로 화면에 출력해줌

2.
```java
    @RequestMapping("/hello-basic")
    public String helloBasic() {
        log.info("helloBasic");
        return "ok";
    }
```
- @RequestMapping("") : 이 애노테이션 안에 적힌 URI로 요청이 오면 해당 메서드를 호출함

```java
@RequestMapping(value = "/mapping-get-v1", method = RequestMethod.GET)
    public String mappingGetV1() {
        log.info("mappingGetV1");
        return "ok";
    }
```
- method = RequestMethod.GET : 2번의 경우에는 request method와 관계없이 모두 해당 핸들러를 호출한 반면, method 필드에 유형을 직접 정의해주면, 해당 method로 요청이 온 경우에만 핸들러를 호출함

4.
```java
@GetMapping(value = "/mapping-get-v2")
    public String mappingGetV2() {
        log.info("mappingGetV2");
        return "ok";
    }
```
- @RequestMapping(method=RequestMethod.GET) 을 축약해서 @GetMapping으로 사용할 수 있음. 이외에도 @PostMapping, @PutMapping 등과 같이 각각의 method 타입 별로 애노테이션 존재

5. 
```java
@GetMapping("/mapping/{userId}")
    public String mappingPath(@PathVariable("userId") String data) {
        log.info("mappingPath userId={}", data);
        return "ok";
    }
```
- 최근에는 쿼리파라미터(~~~?userId=userA) 처럼 사용하는 형태 대신 url에 담아서 파라미터를 전달하는 방식(PathVariable, 경로변수)이 많이 사용되는데, 위의 방식으로 해당 파라미터를 꺼내올 수 있음
- PathVariable의 변수 명과 핸들러에서 받아오는 변수의 이름이 동일한 경우 ("userId") 이부분을 생략할 수 있음

6.
```java
@GetMapping("/mapping/users/{userId}/orders/{orderId}")
    public String mappingPath(@PathVariable String userId, @PathVariable String orderId) {
        log.info("mappingPath userId={}, orderId={}", userId, orderId);
        return "ok";
    }
```
- PathVariable이 여러 개인 경우에도 위의 핸들러처럼 각각 받아올 수 있음

7.
```java
@GetMapping(value = "/mapping-param", params = "mode=debug")
    public String mappingParam() {
        log.info("mappingParam");
        return "ok";
    }
```
- @GetMapping 애노테이션의 params 필드를 통해 쿼리 파라미터로 mode 키값의 value값이 debug인 경우에만 이 핸들러를 호출하도록 세부적으로 매핑 가능

8.
```java
@GetMapping(value = "/mapping-header", headers = "mode=debug")
    public String mappingHeader() {
        log.info("mappingHeader");
        return "ok";
    }
```
- headers 필드를 통해 Request의 header에 mode 필드 안에 debug라는 값이 있는 경우에만 이 핸들러를 호출하도록 세부적으로 매핑 가능


### HTTP 요청 - 기본, 헤더 조회
> Spring은 Client의 Request가 들어올 때, 이를 Handler에서 편리하게 파라미터로 꺼내쓸 수 있도록 알아서 파라미터로 잘 넣어줌

```java
@RequestMapping("/headers")
    public String headers(HttpServletRequest request,
                          HttpServletResponse response,
                          HttpMethod httpMethod,
                          Locale locale,
                          @RequestHeader MultiValueMap<String, String> headerMap,
                          @RequestHeader("host") String host,
                          @CookieValue(value = "myCookie", required = false) String cookie) {
```
- 이처럼 HttpServletRequest 와 Response를 그대로 꺼내올 수도 있음
- HttpMethod, Locale 등의 Header 정보를 직접 꺼내올 수도 있음
- @RequestHeader 애노테이션을 붙여주면 Header 값들을 전부 Map으로 꺼낼 수도 있고, 특정 필드 값을 직접 꺼내올 수도 있음
- @CookieValue 애노테이션은 Cookie 값만 직접 꺼내오는 애노테이션
- 이외에도 수많은 파라미터를 유연하게 제공함
- <mark>이렇게 많은 파라미터를 자동으로 넣어주는 것이 가능한 이유는 adapter가 존재하기 때문</mark>

### HTTP 요청 파라미터 - 쿼리 파라미터, HTML Form

> Client가 Server에 데이터를 직접 전달하는 방식에는 2가지 방식이 존재함. 첫 번째가 쿼리 파라미터 및 HTML Form(POST 요청)으로 전달하는 방식으로 /url?username=hello&age=20 이런 꼴이거나, Form에서 입력하는 경우 POST 요청으로 메세지 body에 쿼리 파라미터처럼 데이터를 전달함. 이 두 방식은 거의 유사하고, 파라미터를 꺼내오는 방법 역시 동일함. 두 번째 방법은 HTTP message body에 데이터를 직접 담아서 요청하는 경우로 주로 JSON 형식으로 전달함. POST, PUT, PATCH 등의 method에서 사용할 수 있음

1. @RequestParm 애노테이션을 사용하자

```java
@ResponseBody
    @RequestMapping("/request-param-v2")
    public String requestParamV2(@RequestParam("username") String memberName,
                                 @RequestParam("age") int memberAge) {

        log.info("username={}, age={}", memberName, memberAge);
        return "ok";
    }
```
- 기본꼴은 이렇게 **@RequestParam("파라미터이름") 변수타입 변수명** 형태로 쿼리 파라미터를 받아올 수 있음
- 만약 파라미터이름과 변수명이 같다면 ("파라미터이름") 이 부분을 생략할 수 있음
- 추가로 변수타입이 String, int, Integer 등의 단순 타입이면 @RequestParam 애노테이션도 생략 가능
- <mark>일반적으로 파라미터 이름 부분만 생략함. 애노테이션까지 생략하면 오히려 헷갈림</mark>

2. @RequestParam 애노테이션의 required 필드

```java
@ResponseBody
    @RequestMapping("/request-param-required")
    public String requestParamRequired(
            @RequestParam(required = true) String username,
            @RequestParam(required = false) Integer age) {

        log.info("username={}, age={}", username, age);
        return "ok";
    }
```
- @RequestParam 애노테이션의 required 필드는 디폴트 값으로 true를 가짐
- required = ture 이면 쿼리 파라미터로 해당 값이 넘어오지 않은 경우 bad request error를 발생시킴
- required = false 이면 쿼리 파라미터로 해당 값이 넘오오지 않아도 null을 입력하여 정상적으로 핸들러 실행함
- defaultValue 필드를 추가로 사용하여 쿼리 파라미터로 값이 넘어오지 않은 경우 디폴트 값으로 사용할 변수 값을 미리 지정해놓을 수도 있음
- 주의 : 쿼리 파라미터로 ?username=  처럼 빈 칸으로 전달된 경우, null이 아닌 "" 빈 문자열로 인식을 하기 때문에 required 조건을 통과할 수 있음

3. Map 형식으로 모든 쿼리 파라미터를 한 번에 가져오기

```java
@ResponseBody
    @RequestMapping("/request-param-map")
    public String requestParamMap(@RequestParam Map<String, Object> paramMap) {

        log.info("username={}, age={}", paramMap.get("username"), paramMap.get("age"));
        return "ok";
    }
```
- @RequestParam 애노테이션으로 받는 변수의 타입을 Map 형식으로 지정하면, 쿼리 파라미터 값들이 전부 이 Map 안에 key 와 value 값으로 담김

4. @ModelAttribute 애노테이션을 사용하자
> 보통 쿼리 파라미터 값을 가져온 이후에 새로운 객체를 만들어서 그 안에 쿼리 파라미터로 가져온 값을 넣어주는 경우가 대부분임. 이를 한번에 수행해주는 기능을 Spring이 제공함

```java
@ResponseBody
    @RequestMapping("/model-attribute-v1")
    public String modelAttributeV1(@ModelAttribute HelloData helloData) {

        log.info("username={}, age={}", helloData.getUsername(), helloData.getAge());
        return "ok";
    }
```
- @ModelAttribute 애노테이션을 사용하면 뒤에 오는 새로운 객체 안에 쿼리 파라미터로 전달받은 값을 넣어서 핸들러에 전달함
- HelloData 클래스의 Setter 를 호출해서 객체를 생성함. 즉, setUsername, setAge 메서드를 호출하는 것
- 만약 Setter가 없거나, 필드명이 다른 경우 오류가 발생함
- @ModelAttribute 애노테이션도 생략 가능하지만 웬만하면 생략하지 말자


### HTTP 요청 메세지 - 단순 텍스트, JSON
> 쿼리 파라미터와 Form으로 전달되는 데이터는 앞서 살펴본 요청 파라미터 처리 방식으로 처리가 가능하지만, HTTP Body에 담겨져 오는 단순 텍스트 및 JSON 같은 요청 메세지들은 다른 방식으로 처리를 해줘야 함

1. Servlet에서 inpustream 처리 하듯이 request와 response 받아오기

```java
@PostMapping("/request-body-string-v1")
    public void requestBodyString(HttpServletRequest request, HttpServletResponse response) throws IOException {
        ServletInputStream inputStream = request.getInputStream();
        String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);

        log.info("messageBody={}", messageBody);

        response.getWriter().write("ok");
    }
```
- ServletInputStream 객체로 body에 담겨져 오는 바이트 스트림을 읽어온 다음 원하는 인코딩 방식으로 String 타입으로 전환
- response.getWriter().write() 메서드로 응답 body에 들어갈 텍스트 넣어줌

2. Spring에서 자동으로 InputStream 과 Writer 객체를 넣어줌

```java
@PostMapping("/request-body-string-v2")
    public void requestBodyString(InputStream inputStream, Writer responseWriter) throws IOException {

        String messageBody = StreamUtils.copyToString(inputStream, StandardCharsets.UTF_8);
        log.info("messageBody={}", messageBody);
        responseWriter.write("ok");
    }
```
- 요청 body의 바이트 스트림을 꺼내오는 과정과 응답 메세지의 Writer를 가져오는 과정을 Spring이 알아서 처리 후 파라미터로 넣어줄 수 있음

3. HttpEntity 사용

```java
@PostMapping("/request-body-string-v3")
    public HttpEntity<String> requestBodyString(HttpEntity<String> httpEntity) throws IOException {

        String messageBody = httpEntity.getBody();

        log.info("messageBody={}", messageBody);

        return new HttpEntity<>("ok");
    }
```
- Spring에서는 Header 와 Body 정보를 편리하게 조회할 수 있는 HttpEntity 객체를 지원해줌
- 즉, 앞서 바이트 스트림으로 읽어오고, 인코딩 방식을 결정하여 String 타입으로 전환하는 과정을 한번에 해결해주는 객체인 HttpEntity를 지원함
- HttpEntity 객체가 직접 가져오고 변환하는 건 아니고, 그저 값을 담는 그릇인데, 이를 가져오고 변환해서 넣어주는 건 adapter에 있는 HttpMessageConverter가 그 과정을 수행하고 넣어줌

4. 

4. 