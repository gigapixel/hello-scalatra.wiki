# Add ORM and DB configuration
We used [Scala-ActiveRecord](https://github.com/aselab/scala-activerecord) as ORM for this tutorial, you can see full documentation from [wiki](https://github.com/aselab/scala-activerecord/wiki)

1. Add following dependencies to build.sbt

  ```scala
  "mysql" % "mysql-connector-java" % "5.1.39",
  "com.github.aselab" %% "scala-activerecord" % "0.3.1"
  ```

1. Create file `application.conf` in `src/main/resources` with following configure 
  
  ```conf
  docker {
    driver = "com.mysql.jdbc.Driver"
    jdbcurl = "jdbc:mysql://<docker-machine ip>:3306/sandbox"
    username = "root"
    password = "1q2w3e4r"
  }
  ```
