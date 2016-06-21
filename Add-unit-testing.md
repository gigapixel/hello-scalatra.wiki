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

1. Create package `demo.servlet` in `test/scala` directory
1. Create file `ProductsSpec.scala` as following

  ```scala
  package demo.servlets

  import org.scalatest.BeforeAndAfter
  import org.scalatra.test.scalatest.ScalatraFlatSpec

  import demo.models._

  class ProductsSpec extends ScalatraFlatSpec with BeforeAndAfter {
    System.setProperty("run.mode", "test")
    addServlet(new Products, "/products")

    before {
      Tables.initialize
    }

    after {
      Tables.cleanup
    }
  }
  ```

1. Add test case for get all products

  ```scala
  it should "return all products" in {
    Product("Test 01", "ForTest").save
    Product("Test 02", "ForTest").save

    get("/products") {
      assert(status == 200)
      assert(body contains "Test 01")
      assert(body contains "Test 02")
    }
  }
  ```

1. Add test case for create product

  ```scala
  it should "save new product" in {
    val json =
    """
      |{
      |  "name": "New Test Product",
      |  "brand": "For Test"
      |}
    """.stripMargin

    post("/products", json) {
      assert(status == 200)
      assert(body contains "New Test Product")
    }
  }
  ```

1. Disable parallel execution in build.sbt (for prevent tests to use shared resources at the same time e.g. db, mock)

  ```sbt
  parallelExecution in Test := false
  ```

1. Run test with command

  ```sh
  > test
  ```
