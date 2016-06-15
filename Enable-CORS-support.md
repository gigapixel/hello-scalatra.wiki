1. Add following import package

  ```scala
  import org.scalatra.CorsSupport
  ```
2. Add CorsSupport to servlet

  ```scala
  class Products extends ScalatraServlet with JacksonJsonSupport with CorsSupport {...}
  ```

3. Add options route to response as following

  ```scala
  options("/*") {
    response.setHeader(
      "Access-Control-Allow-Headers", request.getHeader("Access-Control-Request-Headers")
    )
  }
  ```