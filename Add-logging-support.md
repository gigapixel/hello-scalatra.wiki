We will use [Logback](http://logback.qos.ch) and [scala-logging](https://github.com/typesafehub/scala-logging) for easier to apply logger in servlet

1. Add following dependencies to `build.sbt`

  ```sbt
  "ch.qos.logback" %  "logback-classic" % "1.1.7" % "runtime",
  "com.typesafe.scala-logging" %% "scala-logging" % "3.4.0",
  ```

1. Import `LazyLogging` to Product servlet

  ```scala
  import com.typesafe.scalalogging.LazyLogging
  ```

1. Modify Product servlet to mix LazyLogging

  ```scala
  class Products extends ScalatraServlet with JacksonJsonSupport with CorsSupport with LazyLogging {...}
  ```

1. Then we can log any message via logger object as following
  
  ```scala
  get("/") {
    logger.info("Logging from GET /products")
    ...
  }
  ```