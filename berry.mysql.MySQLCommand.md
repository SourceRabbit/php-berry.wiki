## Description
```php
public function __construct(MySQLConnection $mySQLConnection, String $query = "")
```
MySQLCommand represents a Transact-SQL statement or stored procedure to execute against a MySQL Server database.

## Examples

The following example creates a [MySQLConnection](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLConnection), a [MySQLCommand](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLCommand), and a [MySQLDataReader](https://github.com/SourceRabbit/php-berry/wiki/berry.mysql.MySQLDataReader). The example reads through the data, printing it to the HTML output. Finally, the example closes the MySQLReader and then the MySQLConnection as it exits.

```php
require_once(__DIR__ . "/berry/mysql.php"); // Include php-berry mysql package

// Establish a connection with MySQL server
$connection = new MySQLConnection('localhost', "database_name", "username", "password", "utf8");

$sql = "SELECT ID, FirstName, LastName, Grade FROM students WHERE Grade > ?";
$command = new MySQLCommand($connection, $sql);
$command->Parameters->setDouble(1, 5.5);
$reader = $command->ExecuteReader();
while ($reader->Read())
{
    $studentID = $reader->getValue(0);
    $firstName = $reader->getValue(1);
    $lastName = $reader->getValue(2);
    $grade = $reader->getValue(3);

    echo $firstName . " " . $lastName . " grade is " . $grade;
}
$reader->Close();

$connection->Close();
```