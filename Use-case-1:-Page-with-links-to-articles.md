##Use case 1: Page with links to articles

For pages which contain links to articles, first create a list of article links, by parsing the start page and generating urls.

Post a page 

```POST /v1/createArticleLinks```

Example input json 
 ``` json
 {
     "url": "http://www.infoq.com/news/",
     "indexActions": [
         {
             "actionOrder": 1,
             "actionType": "css-selector",
             "actionTemplate": "#content > div > h2 > a",
             "actionOutputVariable": "anchor",
             "actionReplaceWith": ""
         },
         {
             "actionOrder": 2,
             "actionType": "attribute",
             "actionInput": "anchor",
             "actionTemplate": "href",
             "actionOutputVariable": "uri"
         },
         {
             "actionOrder": 3,
             "actionType": "template",
             "actionTemplate": "http://www.infoq.com${uri}"
         }
     ]
 }
 ```

Example output json
``` json
{
    "urls": [
        {
            "url": "http://www.infoq.com/news/2015/04/benefits-continuous-testing"
        },
        {
            "url": "http://www.infoq.com/news/2015/04/EF-7"
        },
        {
            "url": "http://www.infoq.com/news/2015/03/microservices-logical-services"
        },
        {
            "url": "http://www.infoq.com/news/2015/04/scaling-microservices-gilt"
        }
    ]
}
```

With each article link, the createArticle rest call can be used, to get a complete article

```POST /v1/createArticle```

**TODO** Example input json
