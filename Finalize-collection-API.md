1. Add API to delete specific variant from collection

  ```scala
  delete("/:cid/variants") {
    val cid = params("cid").toLong

    val collection = Collection.find(cid).get
    collection.variants.removeAll()
    collection.save

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("variants" -> collection.variants.asJson))
    )
  }
  ``` 

1. Add API to delete all variants from collection

  ```scala
  delete("/:cid/variants/:vid") {
    val vid = params("vid").toLong
    val cid = params("cid").toLong

    val variant = Variant.find(vid).get
    val collection = Collection.find(cid).get

    collection.variants.remove(variant)
    collection.save

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("variants" -> collection.variants.asJson))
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