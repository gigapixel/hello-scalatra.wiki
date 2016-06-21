1. Create package `demo.models` in test/scala directory
1. Create file `ProductSpec.scala` as following

  ```scala
  package demo.models

  import org.scalatest.BeforeAndAfter
  import org.scalatest.FlatSpec

  import com.github.aselab.activerecord.dsl._

  class ProductSpec extends FlatSpec with BeforeAndAfter {
    System.setProperty("run.mode", "test")

    before {Tables.initialize}
    after {Tables.cleanup}
  }
  ```

1. Add test case for product model

  ```scala
  it should "initialize product model correctly" in {
    val product = Product("Product 01", "For Test")
    
    assert(product.name == "Product 01")
    assert(product.brand == "For Test")
    assert(product.variants.count == 0)
  }
  ```

1. Run test with command
  
  ```sh
  > test
  ```