# Database preparation
1. Add following config to `docker-compose.yml`
  
  ```yml
  database:
    image: mysql:5.7.12
    container_name: demo-db
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: 1q2w3e4r
      MYSQL_DATABASE: sandbox
  ```

1. Update server config to link with database

  ```yml
  server:
    image: tomcat:8.0.33-jre8
    container_name: demo-api
    ports:
      - "8080:8080"
    links:
      - database
  ```

1. Restart containers to build up the database

  ```sh
  docker-compose restart
  ```

1. Connect to database and run following SQL to create products table

  ```sql
  CREATE TABLE `products` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `brand` varchar(255) NOT NULL,
    `name` varchar(255) NOT NULL,
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  ```

1. Add some data for demo

  ```sql
  INSERT INTO products (`brand`, `name`) VALUES ('Apple', 'iPhone 6');
  INSERT INTO products (`brand`, `name`) VALUES ('Apple', 'iPhone 6s');
  INSERT INTO products (`brand`, `name`) VALUES ('Apple', 'iPhone SE');
  ```