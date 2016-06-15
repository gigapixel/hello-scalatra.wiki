1. Modify code in `get("/")` route as following

  ```scala
  get("/") {
    val limit = params("limit").toInt
    Map(
      "message" -> "success",
      "data" -> (1 to limit).map(x => Map(
        "id" -> x, 
        "name" -> "iPhone 10",
        "Brand" -> "Apple"
      ))
    )
  }
  ```
1. Access with following path `http://localhost:8080/products?limit=3`, you will get 3 items of products
1. Add new route to Product servlet as following

  ```scala
  get("/:id") {
    val id = params("limit").toInt
    Map(
      "message" -> "success",
      "data" -> Map(
        "id" -> id, 
        "name" -> "iPhone 10",
        "Brand" -> "Apple"
      )
    )
  }
  ```
1. Access with following path `http://localhost:8080/products/5`, you will get product with specific id