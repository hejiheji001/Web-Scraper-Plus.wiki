# Anti Lazy-Loading

Many page use lazy loading to save their bandwidth, but this will cause problems when we are capturing data(such as comments, items loading by AJAX) in such pages. 

This feature will scroll the page slowly down to the end and force the page to load every resources. The scraper will begin to extract data when Anti Lazy-Loading finished.

This feature is set to `true` by default.

If you want to disable this feature to save the scraping time, please input anything except `true` in the Scrape page as the picture below.

[[https://raw.githubusercontent.com/hejiheji001/web-scraper-chrome-extension/master/docs/wiki/Anti%20LazyLoading.png|alt=Anti Lazy-Loading]]

## Useage:
Make sure the value is set to `true` and then start scraping

## Use case:
This feature is very useful in dealing with pages with lazy loading or so called [Infinite Scroll] like https://plus.google.com/ 


[Infinite Scroll]: https://infinite-scroll.com/demo/full-page/
