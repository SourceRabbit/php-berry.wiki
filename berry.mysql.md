The berry.mysql package includes all necessary tools to read, write and update data to a MySQL Server

## Establish a connection with MySQL
```php
require_once(__DIR__ . "/berry/mysql.php"); // Include php-berry mysql package

// Establish a connection with MySQL server
$connection = new MySQLConnection('localhost', "database_name", "username", "password", 'utf8');

```