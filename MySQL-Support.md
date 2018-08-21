# MySQL Support

The formal work by martinsbaiodis only support to store data into CouchDB & local storage by Chrome. But there are 2 problems:

1. When the data scale becomes large, Chrome will crash and you have a risk of loosing data.

2. Sometimes we need our data be stored into MySQL database or in a relational format*.

## Prerequisites

1. A MySQL server which support JSON data type. ([MySQL V5.7+])

2. A server running [this ArrestDB] which have access to the MySQL server.

3. Create a table which will store the data.
```
CREATE TABLE `sitemap` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `sitemapid` varchar(100) NOT NULL,
  `content` longtext,
  `data` json DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=156 DEFAULT CHARSET=utf8mb4;
```

4. Setup Web Scraper Plus in Option page.

&emsp;&emsp; 4.1 Right click the icon and left click `Option`

&emsp;&emsp; 4.2 Setup as the image below and then click Save

[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/MySQL%20Support.png|alt=Setting MySQL Database]]

&emsp;&emsp; 4.3 Refresh the page and make sure the setting is updated

5. Now your Sitemaps/data scraped will be stored into your MySQL database


*If you need to transform the data structure, you may need to use [Data Filter] and [Custom Columns] together

[this ArrestDB]: https://github.com/hejiheji001/ArrestDB

[MySQL V5.7+]: https://dev.mysql.com/doc/refman/5.7/en/json.html

[Custom Columns]: https://github.com/hejiheji001/web-scraper-chrome-extension/wiki/Custom-Columns

[Data Filter]: https://github.com/hejiheji001/web-scraper-chrome-extension/wiki/Data-Filter