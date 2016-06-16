We will use [Logback](http://logback.qos.ch) and [scala-logging](https://github.com/typesafehub/scala-logging) for easier to apply logger in servlet

1. Add following dependencies to `build.sbt`

  ```sbt
  "ch.qos.logback" %  "logback-classic" % "1.1.7" % "runtime",
  "com.typesafe.scala-logging" %% "scala-logging" % "3.4.0",
  ```

1. Create file `logback.xml` in `src/main/resources` as following

  ```xml
  <configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>%highlight(%level:) %cyan(%logger) - %msg %n</pattern>
      </encoder>
    </appender>
    <root level="DEBUG">
      <appender-ref ref="STDOUT"/>
    </root>
  </configuration>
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