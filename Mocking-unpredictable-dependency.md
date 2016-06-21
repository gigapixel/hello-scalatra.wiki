We can use [Mockito](http://mockito.org) to mocking some unpredictable dependency

1. Add mockito to build.sbt

  ```sbt
  "org.mockito" % "mockito-all" % "1.10.19" % "test"
  ``` 

1. Create package `demo.utils`
1. Create simple `UUID` object to random uuid like

  ```scala
  object UUID {
    def random = java.util.UUID.randomUUID().toString
  }
  ```

1. Create class UUIDSpec to test UUID object (obviously it cannot be test)
  
  ```scala
  package demo.utils

  import org.scalatest.BeforeAndAfter
  import org.scalatest.FlatSpec

  class UUIDSpec extends FlatSpec with BeforeAndAfter {
    it should "generate uuid correctly" in {
      val id = UUID.random
      assert(id == "???")
    }
  }
  ```
  