## Description
```php
public function __construct(string $charset = "UTF-8")
```
The Mailer class provides methods to easy send html content emails with specified encoding. The default encoding of Mailer is UTF-8.

## Mailer.SendEmail
```php
 public function SendEmail(string $htmlContent, string $subject, string $senderAddress, string $senderName, string $recepientEmail): bool
```
### Parameters
* string **$htmlContent** is the content of the email to send.
* string **$subject** is the subject of the email to send.
* string **$senderAddress** is the sender's email address.
* string **$senderName** is the sender's name.
* string **$recepientEmail** is the recipient's email address

### Example
```php
require_once(__DIR__ . "/berry/utils.php"); // Include berry utils package

// Initialize a new Mailer
$mailer = new Mailer();

$htmlContent = '<h1>Email Title</h1>';
$htmlContent .= '<div>Dear customer, this is Elon Musk...</div>';

$subject = "Email subject...";
$fromEmail = "elonmusk@email.com";
$fromTitle = "Elon Musk";
$toEmail = "customer@customerdomain.com";

if (!$mailer->SendEmail($htmlContent, $subject, $fromEmail, $fromTitle, $toEmail))
{
    print "Unable to send the email!";
}
```
