For pages which contain links to articles, first create a list of article links, by parsing the start page and generating urls.

Post a page 

```POST /v1/createArticleLinks```

Example input json 
 ``` json
{
     "url": "https://www.eff.org/deeplinks",
     "indexActions": [
         {
             "order": 1,
             "actionType": "split",
             "template": "div.views-field-view-node > span.field-content > a",
             "outputVariable": "anchor"
         },
         {
             "order": 2,
             "actionType": "attribute",
             "inputVariable": "anchor",
             "template": "href"
         }
     ]
 }
```

Example output json
``` json
{
  "urls": [
    "https://www.eff.org/deeplinks/2015/10/trade-officials-announce-conclusion-tpp-now-real-fight-begins",
    "https://www.eff.org/deeplinks/2015/10/global-coalition-facebook-authentic-names-are-authentically-dangerous-your-users",
    "https://www.eff.org/deeplinks/2015/10/breaking-section-230s-intermediary-liability-protections-wont-fix-harassment",
    "https://www.eff.org/deeplinks/2015/10/eff-urges-california-supreme-court-hear-bad-rap-lyrics-case",
    "https://www.eff.org/deeplinks/2015/09/meet-shahid-buttar-helping-eff-fight-digital-rights-your-hometown",
    "https://www.eff.org/deeplinks/2015/09/argentina-proposes-100-year-plus-copyright-extension-photography",
    "https://www.eff.org/deeplinks/2015/09/defending-against-overreaching-surveillance-ethiopia-surveillance-self-defense-n-0",
    "https://www.eff.org/node/88081"
  ]
}
```

With each article link, the createArticle rest call can be used, to get a complete article

```POST /v1/createArticle```

**TODO** Example input json
