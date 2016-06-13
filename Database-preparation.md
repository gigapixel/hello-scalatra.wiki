# Database preparation
1. Start MySQL
1. Create new database named `demo`
1. Run following SQL to create products table

  ```sql
  CREATE TABLE `products` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `brand` varchar(255) NOT NULL DEFAULT '',
    `name` varchar(255) NOT NULL DEFAULT '',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  ```