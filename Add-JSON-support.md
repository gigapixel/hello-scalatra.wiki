1. Add following dependencies to `build.sbt`

  ```sbt
  "org.scalatra" %% "scalatra-json" % "2.4.0",
  "org.json4s" %% "json4s-jackson" % "3.3.0"
  ```
1. Run `sbt` command and wait until download completed
1. Add import following packages in `Products.scala`

  ```scala
  import org.json4s._
  import org.scalatra.json.JacksonJsonSupport
  ```
1. Add `JacksonJsonSupport` to our Products servlet

  ```scala
  class Products extends ScalatraServlet with JacksonJsonSupport { ... }
  ```
1. Add following code to Products servlet make our servlet can transform JSON

  ```scala
  protected implicit lazy val jsonFormats: Formats = DefaultFormats
  protected override def transformResponseBody(body: JValue): JValue = body.underscoreKeys

  before() {
    contentType = formats("json")
  }
  ```
1. Modify our code to return JSON structure as following

  ```scala
  get("/") {
    Map(
      "message" -> "success", 
      "data" -> Map("name" -> "iPhone 10", "brand" -> "Apple")
    )
  }
  ```
1. Restart server and browse API again will get following result

  ```json
  {
    "message": "success",
    "data": {
      "name": "iPhone 10",
      "brand": "Apple"
    }
  }
  ```