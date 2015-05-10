For pages which contain links to articles, first create a list of article links, by parsing the start page and generating urls.

Post a page 

```POST /v1/createArticleLinks```

Example input json 
 ``` json
{
     "url": "http://docs.scala-lang.org/tutorials/",
     "indexActions": [
         {
             "order": 1,
             "actionType": "split",
             "template": "li.tour-of-scala > a",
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
        "http://docs.scala-lang.org/tutorials/tour/tour-of-scala.html",
        "http://docs.scala-lang.org/tutorials/tour/abstract-types.html",
        "http://docs.scala-lang.org/tutorials/tour/annotations.html",
        "http://docs.scala-lang.org/tutorials/tour/classes.html",
        "http://docs.scala-lang.org/tutorials/tour/case-classes.html",
        "http://docs.scala-lang.org/tutorials/tour/compound-types.html",
        "http://docs.scala-lang.org/tutorials/tour/sequence-comprehensions.html",
        "http://docs.scala-lang.org/tutorials/tour/extractor-objects.html",
        "http://docs.scala-lang.org/tutorials/tour/generic-classes.html",
        "http://docs.scala-lang.org/tutorials/tour/implicit-parameters.html",
        "http://docs.scala-lang.org/tutorials/tour/inner-classes.html",
        "http://docs.scala-lang.org/tutorials/tour/mixin-class-composition.html",
        "http://docs.scala-lang.org/tutorials/tour/nested-functions.html",
        "http://docs.scala-lang.org/tutorials/tour/anonymous-function-syntax.html",
        "http://docs.scala-lang.org/tutorials/tour/currying.html",
        "http://docs.scala-lang.org/tutorials/tour/automatic-closures.html",
        "http://docs.scala-lang.org/tutorials/tour/operators.html",
        "http://docs.scala-lang.org/tutorials/tour/higher-order-functions.html",
        "http://docs.scala-lang.org/tutorials/tour/pattern-matching.html",
        "http://docs.scala-lang.org/tutorials/tour/polymorphic-methods.html",
        "http://docs.scala-lang.org/tutorials/tour/regular-expression-patterns.html",
        "http://docs.scala-lang.org/tutorials/tour/traits.html",
        "http://docs.scala-lang.org/tutorials/tour/upper-type-bounds.html",
        "http://docs.scala-lang.org/tutorials/tour/lower-type-bounds.html",
        "http://docs.scala-lang.org/tutorials/tour/explicitly-typed-self-references.html",
        "http://docs.scala-lang.org/tutorials/tour/local-type-inference.html",
        "http://docs.scala-lang.org/tutorials/tour/unified-types.html",
        "http://docs.scala-lang.org/tutorials/tour/variances.html",
        "http://docs.scala-lang.org/tutorials/tour/views.html",
        "http://docs.scala-lang.org/tutorials/tour/xml-processing.html",
        "http://docs.scala-lang.org/tutorials/tour/default-parameter-values.html",
        "http://docs.scala-lang.org/tutorials/tour/named-parameters.html"
    ]
}
```

With each article link, the createArticle rest call can be used, to get a complete article

```POST /v1/createArticle```

**TODO** Example input json
