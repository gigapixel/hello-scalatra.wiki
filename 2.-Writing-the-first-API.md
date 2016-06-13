# Writing the first API
1. Add new package `demo.servlets` to `src/main/scala`
1. Create file `Products.scala` and add following code
  ```scala
  //* src/main/scala/demo/servlets/Products.scala
  package demo.servlets
  
  import org.scalatra.ScalatraServlet

  class Products extends ScalatraServlet {
    get("/") {
      "Simple products API for demo"
    }
  }
  ```
1. Create file `ScalatraBootstrap.scala` in `src/main/scala` with following code
  ```scala
  //* src/main/scala/ScalatraBootstrap.scala
  import javax.servlet.ServletContext
  import demo.servlets.Products
  
  class ScalatraBootstrap extends LifeCycle {
    override def init(context: ServletContext): Unit = {
      context.mount(new Products, "/products/*")
    }
  }
  ```
1. Create file `web.xml` in `src/main/webapp/WEB-INF` with following config
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <web-app
    xmlns="http://java.sun.com/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
    version="3.0">

    <listener>
      <listener-class>org.scalatra.servlet.ScalatraListener</listener-class>
    </listener>

    <servlet-mapping>
      <servlet-name>default</servlet-name>
      <url-pattern>/*</url-pattern>
    </servlet-mapping>
  </web-app>
  ```