1. Add `hasMany` association to collection model

  ```scala
  case class Collection(name: String) extends ActiveRecord {
    val parentId: Option[Long] = None
    lazy val products = hasAndBelongsToMany[Product]
    lazy val children = hasMany[Collection](foreignKey = "parentId")
    lazy val parent = belongsTo[Collection](foreignKey = "parentId")
  }
  ```

1. Modify get collection by id API as following

  ```scala
  get("/:id") {
    val id = params("id").toInt
    val collection = Collection.find(id).get
    
    val parent = collection.parentId.isDefined match {
      case true => collection.parent.asJson
      case _ => None
    }

    Map(
      "message" -> "success",
      "data" -> (
        collection.toMap
        + ("product" -> collection.products.asJson)
        + ("parent" -> parent)
        + ("children" -> collection.children.asJson)
      )
    )
  }
  ```

1. Restart server and test