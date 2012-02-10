##Getting the constructor
In node, there are two ways of receiving the Readability object:

1.
````javascript
var Readability = require("readabilitySAX").Readability;
```

This will first get the file `node/index.js`, which requires `readabilitySAX.js` and returns it.

2.
````javascript
var Readability = require("readabilitySAX/readabilitySAX.js");
```

This will directly locate the `readabilitySAX.js` file inside the `readabilitySAX` dir inside your `node_modules`.

##Usage

The basic usage is:

```javascript
var readable = new Readability([<object> settings]);
```

###Methods

#####`getTitle()`

#####`getHTML()`

#####`getText()`

#####`getArticle(<String> type = "html")`
Gets an object containing 

#####`onopentagname(<String> name)`, `onattribute(<String> name, <String> value)` & `onclosetag(<String> name)`
ReadabilitySAX should be used with `htmlparser2`. These methods are required for using 

##Settings
These are the options that one may pass to the Readability object:

* `stripUnlikelyCandidates`: Removes elements that probably don't belong to the article. Default: true

* `weightClasses`: Indicates whether classes should be scored. This may lead to shorter articles. Default: true

* `cleanConditionally`: Removes elements that don't match specific criteria (defined by the original Readability). Default: true

* `cleanAttributes`: Only allow some attributes, ignore all the crap nobody needs. Default: true

* `searchFurtherPages`: Indicates whether links should be checked whether they point to the next page of an article. Default: true

* `linksToSkip`: A map of pages that should be ignored when searching links to further pages. Default: {}

* `pageURL`: The URL of the current page. Will be used to resolve all other links and is ignored when searching links. Default: ""

* `type`: The default type of the output of `getArticle()`. Possible values are "html" or "text". Default: "html"

* `resolvePaths`: Indicates whether ".." and "." inside paths should be eliminated. Default: false

##Example

```javascript
var Readability = require("readabilitySAX/readabilitySAX.js"),
    Parser = require("htmlparser2/lib/Parser.js"),
    readable = new Readability({}),
    parser = new Parser(readable, {});

parser.write(require("fs").readFileSync("./foo.html").toString());
console.log(readable.getArticle());
```