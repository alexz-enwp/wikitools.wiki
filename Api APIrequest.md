The APIRequest object is used to handle communication with the wiki. All functions that interact with the wiki use one or more APIRequests. Each object is designed to handle one API query. All HTTP requests are done via POST.

## Constructor
APIRequest has 4 constructor parameters, 2 of which are required:
* `wiki` - A Wiki object corresponding to the site to communicate with **(required)**
* `data` - A Python dictionary of key:value options for the API query **(required)**
* `write` - Specifies whether the request is making a change on the wiki or not, HTTP error handling is different for write queries. For errors on non-write queries, wikitools will print the error info, wait, then try again (the number of retries is set by Wiki.maxwaittime). For write queries, to avoid potentially writing the same data multiple times, it will not retry and will raise the exception (probably a http.client.HTTPException) The default value is `False`.
* `multipart` - Do the HTTP request as "multipart/form-data" rather than "application/x-www-form-urlencoded." This is needed only for file uploads and requires the [poster](http://pypi.python.org/pypi/poster) package to be installed. An APIError will be raised if this is set to true without poster. The default value is `False`.

## Methods
### setMultipart
`setMultipart(multipart=True)`

Switch a request's encoding between "multipart/form-data" used for uploading and "application/x-www-form-urlencoded" used for everything else. This requires the poster package and will raise an APIError if multipart is true and poster isn't available. Set `multipart` to True to use multipart encoding, set to False to use urlencoding. 

### changeParam
`changeParam(param, value)`

Change the `value` of a parameter, `param` (or add a new parameter) in the request parameters. This *must* be used rather than changing the value of the `data` member variable as this function also updates the encoded parameters for the HTTP request and the Content-Length header. It will raise an APIError if you try to change the "format" parameter (which must always be "json" and is set automatically). 

### query
`query(querycontinue=True)`

Do the HTTP request and return a result. 

The querycontinue parameter is **deprecated** and will be removed in the future. It is kept "True" by default for backwards-compatibility. If querycontinue is set to True (the default), and a [query-continue](http://www.mediawiki.org/wiki/API:Query#Continuing_queries) value is found in the results, the query will be automatically continued with the value until a query is done that does not have a query-continue. The returned result will include the results from all queries combined. This method for continuing queries is deprecated within MediaWiki and the functions that attempt to combine the result sets can be inefficient and unreliable. 

To get data that requires multiple continued queries, you should either handle the continuation in your own code or use the `queryGen()` function described below. 

### queryGen
`queryGen()`

queryGen implements an improved way to retrieve continued queries introduced in MediaWiki 1.20. Rather than attempting to hold the entire result set in memory and return it all at once, it is a Python generator function that will yield each result set. 

In many cases, replacing `query(querycontinue=True)` with `queryGen` will be as simple as:

**Before (deprecated)**
```python
##Set up query params
request = api.APIRequest(site, params)
result = request.query(True)
## Process results
```
**After**
```python
##Set up query params
request = api.APIRequest(site, params)
for result in request.queryGen():
    # Process results
```

### Private methods
* `__longQuery` - **(Deprecated)** Implements the querycontinue option by searching for query-continue values and re-running queries with them. Will be removed whenever the querycontinue option is removed.
* `__getRaw` - Gets the raw JSON text from the server, handles HTTP errors
* `__parseJSON` - Transforms the JSON object into a Python object, handles maxlag errors.

## Member variables
### Public
* `sleep` - Controls how long to sleep before trying a request again after an HTTP error. Automatically incremented by __getRaw. This should not be changed and it may be made private in a future release.
* `data` - A shallow copy of (not a reference to) the `data` parameter passed during construction. This can be read, but should not be changed; use `changeParam` instead.
* `iswrite` - The value of the `write` parameter passed during construction. Can be changed, though there isn't much reason to do so.
* `multipart` - The value of the `multipart` parameter passed during construction.  This can be read, but should not be changed; use `setMultipart` instead.
* `encodeddata` - The value of the `data` variable encoded for the HTTP request. This should not be changed and it may be made private in a future release.
* `headers` - The HTTP headers for the HTTP request. This can be changed if you really know what you're doing.
* `wiki` - The value of the `wiki` parameter passed during construction. This cannot be changed and it may be made private in a future release.
* `response` - Contains an [http.client.HTTPMessage](https://docs.python.org/3/library/http.client.html#httpmessage-objects) with headers and other information after `query` is called. Set to False before the request is made.
* `opener` - Contains a [urllib.request.OpenerDirector](https://docs.python.org/3.4/library/urllib.request.html#openerdirector-objects). This should not be modified and may be made private in a future release.
* `request` - Contains a [urllib.request.Request](https://docs.python.org/3.4/library/urllib.request.html#request-objects) object. This should not be changed unless modifying an HTTP header, in which case the following code should be used:
`apireq.request = urllib2.Request(apireq.wiki.apibase, apireq.encodeddata, apireq.headers)`
where apireq is the APIRequest to be modified

### Private
* `_continues` - Used in __longQuery, otherwise unset.
* `_generator` - Used in __longQuery, otherwise unset.

## Examples
See the [MediaWiki API](http://www.mediawiki.org/wiki/API) documentation for information about what information is available from the API and what parameters to use. "format=json" is automatically applied to each request and cannot be overridden.

Get some information about a wiki:
```python
import pprint # Used for formatting the output for viewing, not necessary for most code
from wikitools import wiki, api
site = wiki.Wiki("http://www.mediawiki.org/w/api.php")
params = {'action':'query',
    'meta':'siteinfo',
    'siprop':'general'
}
req = api.APIRequest(site, params)
res = req.query(querycontinue=False)
pprint.pprint(res)
```
This will return something like:
```python
{u'query': {u'general': {u'articlepath': u'/wiki/$1',
                         u'base': u'http://www.mediawiki.org/wiki/MediaWiki',
                         u'case': u'first-letter',
                         u'dbtype': u'mysql',
                         u'dbversion': u'4.0.40-wikimedia-log',
                         u'fallback8bitEncoding': u'windows-1252',
                         u'generator': u'MediaWiki 1.16wmf4',
                         u'lang': u'en',
                         u'mainpage': u'MediaWiki',
                         u'phpsapi': u'apache2handler',
                         u'phpversion': u'5.2.4-2ubuntu5.7wm1',
                         u'rev': 68239,
                         u'rights': u'Creative Commons Attribution-Share Alike 3.0 Unported',
                         u'script': u'/w/index.php',
                         u'scriptpath': u'/w',
                         u'server': u'http://www.mediawiki.org',
                         u'sitename': u'MediaWiki',
                         u'time': u'2010-06-26T19:08:50Z',
                         u'timeoffset': 0,
                         u'timezone': u'UTC',
                         u'variantarticlepath': False,
                         u'wikiid': u'mediawikiwiki',
                         u'writeapi': u''}}}
```
