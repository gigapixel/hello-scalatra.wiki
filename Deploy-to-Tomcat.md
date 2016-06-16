In this tutorial we will use [Docker](https://www.docker.com) to build sandbox environment

1. Create docker machine to run tomcat container
  
  ```sh
  docker-machine create --driver virtualbox sandbox-machine
  ```

1. Attach new machine to shell

  ```sh
  eval $(docker-machine env sandbox-machine)
  ```

1. Create file `docker-compose.yml` to project root as following

  ```yml
  server:
    image: tomcat:8.0.33-jre8
    container_name: demo-api
    ports:
      - "8080:8080"
  ```

1. Build up the server 
  
  ```sh
  docker-compose up -d
  ```

1. Deployment just copy war file to tomcat webapps directory

  ```sh
  docker cp target/scala-2.11/<filename>.war demo-api:/usr/local/tomcat/webapps/ROOT.war
  ```

1. To stop containers use following command

  ```sh
  docker-compose stop
  ```
