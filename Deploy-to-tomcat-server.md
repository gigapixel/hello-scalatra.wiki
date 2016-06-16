1. Start tomcat container

  ```sh
  docker-compose start
  ```

1. Deployment is just copy war file to tomcat webapps directory

  ```sh
  docker cp target/<filename>.war demo-api:/usr/local/tomcat/webapps/ROOT.war
  ```

1. For more convenience, we can create sbt task to deploy our app

  ```sbt
  lazy val deploy = taskKey[Unit]("deploy")
  deploy := {
    "docker cp target/<filename>.war demo-api:/usr/local/tomcat/webapps/ROOT.war" !
  }
  ```

1. Then we can deploy by run sbt task

  ```sh
  > deploy
  ```