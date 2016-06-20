1. Add new package `demo.models` to project
1. Create file `Product.scala` in `demo.models`
1. Create Product model with following code

  ```scala
  package demo.models

  import com.github.aselab.activerecord._

  case class Product(name: String, brand: String) extends ActiveRecord 

  object Product extends ActiveRecordCompanion[Product]
  ```
1. Create file `Tables.scala` in `demo.model`
1. Create table mapping with following code

  ```scala
  package demo.models

  import com.github.aselab.activerecord._
  import com.github.aselab.activerecord.dsl._

  object Tables extends ActiveRecordTables {
    val products = table[Product]
  }
  ```