CrawlerDetector class implements methods to detect crawlers and bots, such as Googlebot, Bingbot, Ahrefsbot and others, visiting the website.

### Example
The following example initializes a CrawlerDetector object and checks if the current client visiting the website is a crawler.
```php
require_once(__DIR__ . "/berry/utils.php"); // Include berry utils package

$crawlerDetector = new CrawlerDetector();
$crawlerName = $crawlerDetector->getCrawlerName();

if ($crawlerName != "")
{
    print "Crawler Detected: " . $crawlerDetector;
}
```