1. Import models to Products servlet
  
  ```scala
  import demo.models._
  import com.github.aselab.activerecord.dsl._
  ```

1. Modify API to get all products as following

  ```scala
  get("/") {
    val products = Product.all
    Map("message" -> "success", "data" -> products.asJson)
  }
  ```

1. Modify API to get product by id as following

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val product = Product.find(id).get

    Map("message" -> "success", "data" -> product.asJson)
  }
  ```

1. Modify API to create new product as following

  ```scala
  post("/") {
    val body = parsedBody.extract[Map[String, Any]]
    val name = body("name").toString
    val brand = body("brand").toString

    val product = Product(name, brand)
    product.save()

    Map("message" -> "success", "data" -> product.asJson)
  }
  ```

1. Import tables mapping to ScalatraBootstrap file

  ```scala
  import demo.models.Tables
  ```

1. Set `run.mode` property in ScalatraBootstrap class

  ```scala
  System.setProperty("run.mode", "docker")
  ```

1. Add tables initialize and cleanup

  ```scala
  override def init(context: ServletContext): Unit = {
    Tables.initialize
    context.mount(new Products, "/products/*")
  }

  override def destroy(context: ServletContext): Unit = {
    Tables.cleanup
  }
  ```