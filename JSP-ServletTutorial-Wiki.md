Welcome to the **JSP-ServletTutorial** wiki!

# Understanding Servlet


# Servlet Xml Configuration

**web.xml** - called `deployment descriptor`, is a xml file which contains information about servlet configuration information.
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
