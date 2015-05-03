For pages which contain links to articles, first create a list of article links, by parsing the start page and generating urls.

Post a page 

```POST /v1/createArticleLinks```

Example input json 
 ``` json
 {
     "url": "http://www.infoq.com/news/",
    "indexActions": [
        {
            "order": 1,
            "actionType": "css-selector",
            "template": "#content > div > h2 > a",
            "outputVariable": "anchor",
            "replaceWith": ""
        },
        {
            "order": 2,
            "actionType": "attribute",
            "inputVariable": "anchor",
            "template": "href",
            "outputVariable": "uri"
        },
        {
            "order": 3,
            "actionType": "template",
            "template": "http://www.infoq.com${uri}"
        }
    ]
 }
 ```

Example output json
``` json
{
    "urls": [
        "http://www.infoq.com/news/2015/04/benefits-continuous-testing",
        "http://www.infoq.com/news/2015/04/EF-7",
        "http://www.infoq.com/news/2015/03/microservices-logical-services"
    ]
}
```

With each article link, the createArticle rest call can be used, to get a complete article

```POST /v1/createArticle```

**TODO** Example input json
