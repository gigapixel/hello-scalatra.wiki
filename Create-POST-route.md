1. Add new POST route to Products servlet as following

  ```scala
  post("/") {
    val body = parsedBody.extract[Map[String, Any]]
    Map("message" -> "success", "data" -> body)
  }
  ```
1. Create POST request with following JSON

  ```json
  {
    "name": "Galaxy S10",
    "brand": "Samsung"
  }
  ```
1. After send you will see the same data in JSON response