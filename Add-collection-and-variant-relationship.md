1. Create table to keep relationship

  ```sql
  CREATE TABLE `collections_variants` (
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
    lazy val variants = hasAndBelongsToMany[Variant]
  }
  ```

1. Add API to get collection by id (also return variants in collection)

  ```scala
  get("/:id") {
    val id = params("id").toInt
    val collection = Collection.find(id).get
    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("variants" -> collection.variants.asJson))
    )
  }
  ```

1. Add API to put variant to collection

  ```scala
  put("/:cid/variants/:vid") {
    val vid = params("vid").toLong
    val cid = params("cid").toLong

    val variant = Variant.find(vid).get
    val collection = Collection.find(cid).get

    collection.variants.find(vid).isEmpty match {
      case true =>
        collection.variants << variant
        collection.save
      case _ =>
    }

    Map(
      "message" -> "success",
      "data" -> (collection.toMap + ("variants" -> collection.variants.asJson))
    )
  }
  ```

1. Add `hasAndBelongsToMany` to Variant model add following

  ```scala
  case class Variant(size: String, color: String) extends ActiveRecord {
    val productId: Long = 0
    lazy val product = belongsTo[Product]
    lazy val collections = hasAndBelongsToMany[Collection]
  }
  ```

1. Modify get variant by id API as following

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val variant = Variant.find(id).get
    Map(
      "message" -> "success",
      "data" -> (variant.toMap
        + ("product" -> variant.product.toMap)
        + ("collections" -> variant.collections.asJson)
      )
    )
  }
  ```