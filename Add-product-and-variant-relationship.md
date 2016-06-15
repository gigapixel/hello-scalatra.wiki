We will add one-to-many relationship for Product and Variant as following

1. Add `hasMany` relationship to Product model as following

  ```scala
  case class Product(name: String, brand: String) extends ActiveRecord {
    lazy val variants = hasMany[Variant]
  }
  ```

1. Modify get product API to return variants data as following

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val product = Product.find(id).get
    Map(
      "message" -> "success",
      "data" -> (product.toMap + ("variants" -> product.variants.asJson))
    )
  }
  ```

1. Add `belongsTo` relationship to Variant model as following

  ```scala
  case class Variant(size: String, color: String) extends ActiveRecord {
    val productId: Long = 0
    lazy val product = belongsTo[Product]
  }
  ```

1. Modify get variant API to return product data as following

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val variant = Variant.find(id).get
    Map(
      "message" -> "success",
      "data" -> (variant.toMap + ("product" -> variant.product.toMap))
    )
  }
  ```