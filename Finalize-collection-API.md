1. Add API to delete specific product from collection

  ```scala
  delete("/:cid/products/:pid") {
    val pid = params("pid").toLong
    val cid = params("cid").toLong

    val product = Product.find(pid).get
    val collection = Collection.find(cid).get

    collection.products.remove(product)
    collection.save

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("products" -> collection.products.asJson))
    )
  }
  ``` 

1. Add API to delete all products from collection

  ```scala
  delete("/:cid/products") {
    val cid = params("cid").toLong

    val collection = Collection.find(cid).get
    collection.products.removeAll()
    collection.save

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("products" -> collection.products.asJson))
    )
  }
  ```

1. Add API to move collection to another parent

  ```scala
  put("/:cid/parent/:pid") {
    val pid = params("pid").toLong
    val cid = params("cid").toLong

    val parent = Collection.find(pid).get
    val collection = Collection.find(cid).get

    collection.parent := parent
    collection.save

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("parent" -> collection.parent.asJson))
    )
  }
  ```