Berry's MySQLConnection

## MySQLConnection Class Methods
| Method | Description | 
| ------------- | ------------- |
|constructor($serverIP, $database, $user, $password, $charset = "")|Constructs a new MySQLConnection|
|MySQLConnection.**EscapeString**(String $string):String |Escapes special characters in a string for use in an SQL statement, taking into account the current charset of the connection|

## MySQLConnection Examples
The following simple examples will try to explain the use of Berry's MySQLConnection object