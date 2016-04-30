Welcome to the **JSP-ServletTutorial** wiki!

# Understanding Servlet

* Servlet extends HttpServlet class from `javax.servlet.http.HttpServlet`.
* Whenever client request from browser, it has URL and make request. 
* Tomcat gets the request and creates `HttpServletRequest`(request) & `HttpServletResponse`(response) object. Based on the URL it identifies which web application to call & which servlet need to run & hands over the request & response object.
* HttpServletRequest - contains the details about the request what browser made. It could have query parameter or post.
* HttpServletResponse - contains the response from servlet and Tomcat renders the HTML content to browser.
* Understanding the URL : `http://localhost:8080/SimpleServletProj/SimpleServletPath`
```
http://localhost:8080 --  Define Tomcat instance
http://localhost:8080/SimpleServletProj -- SimpleServletProj is a context root
http://localhost:8080/SimpleServletProj/SimpleServletPath -- SimpleServletPath is path or url pattern
```

# Servlet Xml Configuration

**web.xml** -- called `deployment descriptor`, is a xml file which contains information about servlet configuration information.
```
<web-app>
     <servlet>
           <servlet-name>SimpleServlet</servlet-name>
           <servlet-class>com.tutorial.SimpleServlet</servlet-class>
     </servlet>
     <servlet-mapping>
           <servlet-name>SimpleServlet</servlet-name>
           <url-pattern>/SimpleServletPath</url-pattern>
     </servlet-mapping>
</web-app>
```
# Passing Parameter in Request
* We can pass parameter by appending name & value in URL. This can be accessed through request getParameter() method.
* This is sent as `GET` method. `doGet()` method will be called of servlet.
```
http://localhost:8080/SimpleServletProj/SimpleServletPath?userName=Kishore&userId=4
userName & userId are parameter which are passed through URL.
```
* Another way to send parameter is through `POST` method.
* When submit the html <form> it goes as POST and request parameter goes as part of request body.
* `doPost()` method gets called of servlet class.

# Understanding GET & POST
* GET - All the request parameter goes as part of URL which gets appended in the URL and goes as query parameter.
* POST - Request goes as part of request body.

* GET - When we refresh the browser, it execute the servlet again & again and renders the same result.
* POST - When we refresh the browser, browser prompts for user confirmation, and mention the same action will be repeated.

# Scope
* Request - 
* Session - There will be different session per user or per browser.
          - HttpSession is accessed though request object using `request.getSession()` method. 
* Context - There will be only one object of context per web application. Accessible across entire application, Shared              
            across servlets & users. Like Initialization code or DB Connection.
          - ServletContext is accessed though request object using `request.getServletContext()` method.

* All these objects are provided by Tomcat.
* Request/Response objects are created for every access or request by Tomcat.
* 

# Understanding init, service & servletConfig
* Before calling doGet() or doPost() method, init() & service() method is called by the Tomcat.
* init() & service() defined in GenericServlet class.

**init()** 
* This is called only once when servlet is initialized and object is created. 
* It takes servletConfig as parameter.
* It also called init() without any method argument at the end.

**service()**
* Its abstract method defined in GenericServlet and implementation is provided in HttpServlet class. 
* It type cast the ServletRequest to HttpServletRequest and ServletResponse to HttpServletResponse and then calls the another service() which takes HttpServletRequest & HttpServletResponse as parameter.
* This method will actually decide which HTTP method to call either doGet() or doPost() etc.
* This is called for every request or access. 

**servletConfig**

# Understanding JSP
