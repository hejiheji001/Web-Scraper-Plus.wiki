The `Selectors` of a `Sitemap` is a tree-like structure. A `Basic Selector` or `Leaf Selector` in `Tree` is a node which DO NOT contain any childs.

An example of `Selectors`
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/Selector.png|alt=Selector]]`

`Selector` like "keyword_4_p3_city_name", "keyword_4_p3_city_data" and "keyword_4_prefix" are `Basic Selectors`.

## Use cases:
The data captured by a `Basic Selector` is completely depend on the selector itself and will never combine with data its siblings.

In this way, by setting a [Data Filter] on a `Basic Selector` you are able to process the "clean data" without confusion. 

The processed data of a `Basic Selector` will send to its parent node and combine with data from other child nodes.

Before [Data Filter]:
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/DataFilter1.png|DataFilter1]]

After [Data Filter]:
[[https://github.com/hejiheji001/web-scraper-chrome-extension/blob/master/docs/wiki/DataFilter2.png|DataFilter2]]

For more details please check [Data Filter]

[Data Filter]: https://github.com/hejiheji001/web-scraper-chrome-extension/wiki/Data-Filter