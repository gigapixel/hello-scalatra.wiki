We will use [ScalaTest](http://www.scalatest.org) and [H2](http://www.h2database.com) for our unit testing

1. Add following dependencies to build.sbt

  ```sbt
  "com.h2database" % "h2" % "1.4.192" % "test",
  "org.scalatest" %% "scalatest" % "2.2.6" % "test",
  "org.scalatra" %% "scalatra-scalatest" % "2.4.0" % "test"
  ```

1. Add following config for testing to application.conf 

  ```conf
  test {
    driver = "org.h2.Driver"
    jdbcurl = "jdbc:h2:mem:test"
  }
  ```
