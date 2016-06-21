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

    before {Tables.initialize}
    after {Tables.cleanup}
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

1. Run test with command

  ```sh
  > test
  ```
