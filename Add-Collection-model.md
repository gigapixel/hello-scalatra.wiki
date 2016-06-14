1. Create collections table

  ```sql
  CREATE TABLE `collections` (
    `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
    `name` varchar(255) NOT NULL DEFAULT '',
    `parent_id` bigint(20) DEFAULT NULL,
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  ```

1. Add initial data for test

  ```sql
  INSERT INTO `collections` (parent_id, NAME) VALUES (NULL, 'root');
  INSERT INTO `collections` (parent_id, NAME) VALUES (0, 'Mobiles');
  INSERT INTO `collections` (parent_id, NAME) VALUES (0, 'Tablets');
  ```

1. Create file `Collection.scala` in `demo.models`
1. Create Collection model as following

  ```scala
  package demo.models

  import com.github.aselab.activerecord._

  case class Collection(name: String) extends ActiveRecord {
    val parentId: Option[Long] = None
  }

  object Collection extends ActiveRecordCompanion[Collection]
  ```

1. Add mapping to Tables.scala

  ```scala
  val collections = table[Collection]
  ```

1. Create file `Collections.scala` in `demo.servlets`
1. Create Collections servlet as following

  ```scala
  package demo.servlets

  import org.scalatra.{CorsSupport, ScalatraServlet}
  import org.json4s._

  import org.scalatra.json.JacksonJsonSupport
  import com.github.aselab.activerecord.dsl._

  import demo.models._

  class Collections extends ScalatraServlet with JacksonJsonSupport with CorsSupport {
    protected implicit lazy val jsonFormats: Formats = DefaultFormats
    protected override def transformResponseBody(body: JValue): JValue = body.underscoreKeys

    before() {
      contentType = formats("json")
    }
  }
  ```

1. Add API to get all collections

  ```scala
  get("/") {
    val collections = Collection.all
    Map("message" -> "success", "data" -> collections.asJson)
  }
  ```

1. Mount Collections servlet in ScalatraBootstrap.scala

  ```scala
  context.mount(new Collections, "/collections/*")
  ```

1. Restart server and test
