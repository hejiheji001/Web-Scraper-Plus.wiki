The `Selectors` of a `Sitemap` is a tree-like structure. A `Wrapping Selector` or `Branch Selector` in `Tree` is a node which CONTAINS child(s).

An example of `Selectors`
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/Selector.png|alt=Selector]]`

`Selector` like "index", "keyword_4" and "keyword_4_p5" are `Wrapping Selectors`.

## Use cases:
The data returned by a `Wrapping Selector` will be the conjunction of its child selectors(will return a JSON array of JSON objects). 

The data format of `First Wrapping Selector` of `_root`(in the image above, `index` is the first node of `_root`) will determine the final structure and format when you preview or scrape the web page.

In this way, by setting a [Data Filter] on a `Wrapping Selector` you are able to reformat/reconstruct the data and transform it to your desired format.

You can also define the [Custom Columns] if you have changed the headers(keys) of your data.

> If you have more than 1 `First Wrapping Selector`, then you should create a new `Wrapping Selector` and set it to as the new `First Wrapping Selector`.

Before [Data Filter] and [Custom Columns]:
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/DataFilter3.png|DataFilter3]]

After [Data Filter] and [Custom Columns]:
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/DataFilter4.png|DataFilter4]]

For more details please check [Data Filter] and [Custom Columns]

[Data Filter]: https://github.com/hejiheji001/web-scraper-chrome-extension/wiki/Data-Filter

[Custom Columns]: https://github.com/hejiheji001/web-scraper-chrome-extension/wiki/Custom-Columns