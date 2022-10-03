# Description
```php
 public function __construct(string $charset = "UTF-8")
```
EMail class represents a simple e-mail message.

# Example
```php
require_once(__DIR__ . "/berry/email.php"); // Include berry email package

$htmlContent = '<h1>Email Title</h1>';
$htmlContent .= '<div>Dear customer, this is Elon Musk...</div>';

$email = new EMail();
$email->setSenderAddress("elonmusk@email.com");
$email->setSenderName("Elon Musk");
$email->setSubject("This is a test");
$email->setHTMLContent($htmlContent);
$email->setRecipientAddress("customer@customerdomain.com");

// Send the email
if ($email->Send())
{
    print "Email sent!";
}
else
{
    print "Unable to send the email!";
}
```