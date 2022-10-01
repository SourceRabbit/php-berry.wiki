## Description
```php
 public function __construct($serverIP, $database, $user, $password, $charset = "")
```
MySQLConnection class represents a connection to a MySQL Server database. 

## Example

The following example creates a [MySQLCommand](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLCommand) and a [MySQLConnection](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLConnection). The MySQLConnection is opened and set as the Connection for the MySQLCommand. The example then calls ExecuteQuery. To accomplish this, the ExecuteQuery is passed a MySQLConnection and a query string that is a Transact-SQL UPDATE  statement. The connection is closed using the $connection->Close();

```php
require_once(__DIR__ . "/berry/mysql.php"); // Include php-berry mysql package

// Establish a connection with MySQL server
$connection = new MySQLConnection('localhost', "database_name", "username", "password", "utf8");

$query = "UPDATE students SET Grade=9 WHERE ID=4";
$command = new MySQLCommand($connection,$query);
$affectedRows = $command->ExecuteQuery(); // Execute query and keep number of affected rows

print "Affected rows: " . $affectedRows;

$connection->Close();
```

## Constructors
| Constructor | Description | 
| ------------- | ------------- |
| MySQLConnection($serverIP, $database, $user, $password, $charset = "") |Initializes a new instance of the MySQLConnection |

## Methods
| Method| Description | 
| ------------- | ------------- |
| MySQLConnection.**EscapeString**(string $string)| Escapes special characters in a string for use in an SQL statement, * taking into account the current charset of the connection. |
| MySQLConnection.**Close()**| Closes this MySQLConnection |