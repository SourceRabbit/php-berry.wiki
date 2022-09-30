The AES256Encryption class provides methods to encrypt and decrypt Stings using the famous AES 256bit encryption algorithm.

## Example

```php
require_once(__DIR__ . "/berry/encryption.php"); // Include berry encryption package

$encryptionKey = "(s88(VGgQNfeY5z4^ED!M)6HzKyruNw("; // 32-bit encryption key
$stringToEncrypt = "Hello World!";

print "Original String: " . $stringToEncrypt."<br>";

$encryptedString = AES256Encryption::encrypt($encryptionKey,$stringToEncrypt);
print "Encrypted String: " . $encryptedString."<br>";

$descryptedString = AES256Encryption::decrypt($encryptionKey, $encryptedString);
print "Decrypted String: " . $descryptedString."<br>";
```