1. Create variants table

  ```sql
  CREATE TABLE `variants` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `color` varchar(255) NOT NULL,
    `size` varchar(255) NOT NULL,
    `product_id` bigint(20) NOT NULL DEFAULT '0',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  ```  

1. Add some data for demo

  ```sql
  INSERT INTO `variants` (product_id, size, color) VALUES (1, '16GB', 'Gold');
  INSERT INTO `variants` (product_id, size, color) VALUES (1, '16GB', 'Rose Gold');
  INSERT INTO `variants` (product_id, size, color) VALUES (1, '16GB', 'Silver');
  INSERT INTO `variants` (product_id, size, color) VALUES (1, '16GB', 'Space Grey');
  ```

1. Create file `Variant.scala` in `demo.models`
1. Create Variant model as following
  
  ```scala
  package demo.models

  import com.github.aselab.activerecord._

  case class Variant(size: String, color: String) extends ActiveRecord {
    val productId: Long = 0
  }

  object Variant extends ActiveRecordCompanion[Variant]
  ```

1. Add mapping to `Tables.scala`
  
  ```scala
  val variants = table[Variant]
  ```

1. Create file `Variants.scala` in `demo.servlets`
1. Create Varaints servlet as following

  ```scala
  package demo.servlets

  import org.scalatra.{CorsSupport, ScalatraServlet}
  import org.json4s._

  import org.scalatra.json.JacksonJsonSupport
  import com.github.aselab.activerecord.dsl._

  import demo.models._

  class Variants extends ScalatraServlet with JacksonJsonSupport with CorsSupport {
    protected implicit lazy val jsonFormats: Formats = DefaultFormats
    protected override def transformResponseBody(body: JValue): JValue = body.underscoreKeys

    before() {
      contentType = formats("json")
    }
  }
  ```

1. Add API to get variant by id

  ```scala
  get("/:id") {
    val id = params("id").toLong
    val variant = Variant.find(id).get
    Map("message" -> "success", "data" -> variant.asJson)
  }
  ```

1. Mount Variants servlet in `ScalatraBootstrap.scala`

  ```scala
  context.mount(new Variants, "/variants/*")
  ```

1. Restart server and test