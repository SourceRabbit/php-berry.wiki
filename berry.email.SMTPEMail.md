# Description
```php
 public function __construct()
```
The [SMTPEmail](https://github.com/SourceRabbit/php-berry/blob/main/berry/email/SMTPEMail.php) class represents a complete email message intended to be sent via direct, from PHP to SMTP server connection, rather than the "traditional" way offered by PHP's [mail](https://www.php.net/manual/en/function.mail.php) command. This class was originaly created as a "wrapper" of [PHPMailer](https://github.com/PHPMailer/PHPMailer) and is written to always be compatible in future versions even if PHPMailer is replaced.


# Example for SMTP with plain text authentication
```php
require_once(__DIR__ . "/berry/email.php"); // Include berry email package

$htmlContent = '<html>';
$htmlContent .= '<body>';
$htmlContent .= '<h1>Email Title</h1>';
$htmlContent .= '<div>Dear customer, this is the server's administrator...</div>';
$htmlContent .= '</body>';
$htmlContent .= '</html>';

$smtpEmail = new SMTPEMail("localhost", 25, "email@domain.com", "password", "");
$smtpEmail->setFrom("admin@domain.com", "Server Administrator");
$smtpEmail->addTo("client@otherdomain.com");
$smtpEmail->setSubject("Email Subject");
$smtpEmail->setHtmlMessage($htmlContent);

// Send the email
if ($smtpEmail ->Send())
{
    print "Email sent!";
}
else
{
    print "Unable to send the email!";
}
```

# Example for SMTP with TLS Encryption authentication
```php
require_once(__DIR__ . "/berry/email.php"); // Include berry email package

$htmlContent = '<html>';
$htmlContent .= '<body>';
$htmlContent .= '<h1>Email Title</h1>';
$htmlContent .= '<div>Dear customer, this is the server's administrator...</div>';
$htmlContent .= '</body>';
$htmlContent .= '</html>';

$smtpEmail = new SMTPEMail("localhost", 587, "email@domain.com", "password", "tls");
$smtpEmail->setFrom("admin@domain.com", "Server Administrator");
$smtpEmail->addTo("client@otherdomain.com");
$smtpEmail->setSubject("Email Subject");
$smtpEmail->setHtmlMessage($htmlContent);

// Send the email
if ($smtpEmail->Send())
{
    print "Email sent!";
}
else
{
    print "Unable to send the email!";
}
```