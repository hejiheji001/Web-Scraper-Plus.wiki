#### This feature only works when storage type is set to MySQL

The data we captured can be duplicate because of some reasons and we need a way to make our data unique.

This feature is set to `true` by default

If you want to disable this feature to save the scraping time, please input anything except true in the Scrape page as the picture below.

[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/Distinct.png|alt=Distinct]]

## Usage
Make sure the value is set to true and then start scraping

## Use cases:
There are some situations which cause data duplication:

1. The crash of Chrome. 

&emsp;&emsp;&emsp;I think this is the main reason. You can't figure out which URLs are not scrapped. 

&emsp;&emsp;&emsp;The only way is restart the `Sitemap` which stopped. Data will be captured again when you restart a `Sitemap`.

2. The mistake in selectors or pages. 

&emsp;&emsp;&emsp;Sometimes scraper will get duplicate data because there are errors in your `Selector` or just in the page you are scraping