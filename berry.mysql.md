The berry.mysql package includes all necessary tools to read, write and update data to a MySQL Server

## Establish a connection with MySQL
```php

$connection = new MySQLConnection('localhost', "database_name", "username", "password", 'utf8');

```