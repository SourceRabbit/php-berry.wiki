The **berry.mysql** package includes all necessary tools to read, write and update data to a MySQL Server.
* [MySQLConnection](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLConnection)
* [MySQLCommand](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLCommand)

## Fast MySQL Example

### Insert Data Example
```php
require_once(__DIR__ . "/berry/mysql.php"); // Include php-berry mysql package

// Establish a connection with MySQL server
$connection = new MySQLConnection('localhost', "database_name", "username", "password", "utf8");

$sql = 'INSERT INTO `Employees` (`FirstName`,`LastName`,`Email`,`PhoneNumber`,`Salary`) VALUES (?,?,?,?,?)';
$command = new MySQLCommand($connection, $sql);
$command->Parameters->setString(1, "Nikos");
$command->Parameters->setString(2, "Siatras");
$command->Parameters->setString(3, "email@email.com");
$command->Parameters->setInteger(4, 2100000000);
$command->Parameters->setDouble(5, 1000);
$command->ExecuteQuery();
$recordID = $command->$command->getLastInsertID(); // This returns the Auto Increment ID
echo 'New employee inserted. Record ID is ' . $recordID . '<br>';

$connection->Close();
```
