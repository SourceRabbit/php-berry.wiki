berry.encryptionAES128Encryption


```php
require_once(__DIR__ . "/berry/encryption.php"); // Include berry encryption package

$encryptionKey = "%u#bmQjfhTws&(y%"; // 16-bit ecnryption key
$stringToEncrypt = "Hello World!";

print "Original String: " . $stringToEncrypt."<br>";

$encryptedString = AES128Encryption::encrypt($encryptionKey,$stringToEncrypt);
print "Encrypted String: " . $encryptedString."<br>";

$descryptedString = AES128Encryption::decrypt($encryptionKey, $encryptedString);
print "Decrypted String: " . $descryptedString."<br>";
```