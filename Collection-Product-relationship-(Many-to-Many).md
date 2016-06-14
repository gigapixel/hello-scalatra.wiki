1. Create table to keep relationship

  ```sql
  CREATE TABLE `collections_products` (
    `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
    `left_id` bigint(20) NOT NULL,
    `right_id` bigint(20) NOT NULL,
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  ```

1. Add `hasAndBelongsToMany` relation to Collection model as following

  ```scala
  case class Collection(name: String) extends ActiveRecord {
    val parentId: Option[Long] = None
    lazy val products = hasAndBelongsToMany[Product]
  }
  ```

1. Add API to get collection by id (also return products in collection)

  ```scala
  get("/:id") {
    val id = params("id").toInt
    val collection = Collection.find(id).get
    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("products" -> collection.products.asJson))
    )
  }
  ```

1. Add API to put product to collection

  ```scala
  put("/:collection_id/products/:product_id") {
    val productId = params("product_id").toLong
    val collectionId = params("collection_id").toLong

    val product = Product.find(productId).get
    val collection = Collection.find(collectionId).get

    collection.products.find(productId).isEmpty match {
      case true =>
        collection.products << product
        collection.save()
      case _ => None
    }

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("products" -> collection.products.asJson))
    )
  }
  ```

1. Add `hasAndBelongsToMany` to Product model add following

  ```scala
  case class Product(name: String, brand: String) extends ActiveRecord {
    lazy val variants = hasMany[Variant]
    lazy val collections = hasAndBelongsToMany[Collection]
  }
  ```

1. Modify get product by id API as following

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val product = Product.find(id).get
    Map(
      "message" -> "success",
      "data" -> (product.toMap
        + ("variants" -> product.variants.asJson)
        + ("collections" -> product.collections.asJson)
      )
    )
  }
  ```

1. Restart server and test