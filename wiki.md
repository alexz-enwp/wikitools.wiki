wiki.py is a module that defines the MediaWiki wiki being worked with. It is always used as every other object requires a Wiki object to be passed to the constructor. It handles logins, session cookies, and anything else that needs to persist between API queries.

## Objects
wiki.py defines 2 objects

### Wiki
A Wiki object stores session information, handles logins, and stores information about the MediaWiki wiki being worked with. Full documentation and examples can be found at [[wiki.Wiki]]

### Namespace
The Namespace object is used to define namespace "constants" designed for use in API queries. They're a subclass of Python integers, with the bitwise OR (|) operator overridden to produce a string for namespace combinations in API queries. When a Wiki object is created (or after login if it's read-restricted), it will contain the namespace constants as attributes, based on the canonical namespace names in all caps prefixed with NS_.

For example, to limit an API query to the template talk and category talk namespaces, rather than looking up the corresponding numbers, you can do:
```python
from wikitools import wiki, api
site = wiki.Wiki("http://www.mediawiki.org/w/api.php")
params = {'action':'query',
    'list':'usercontribs',
    'ucuser':'Example',
    'ucnamespace':site.NS_TEMPLATE_TALK|site.NS_CATEGORY_TALK
}
req = api.APIRequest(site, params)
result = req.query(False)
```
```site.NS_TEMPLATE_TALK|site.NS_CATEGORY_TALK``` will produce ```'11|15'```

And since they function as integers, they can be directly compared with namespace numbers in API query results.
```python
# Set up the Wiki object and API query
result = req.query(False)
for entry in result['query']['recentchanges']:
    if entry['ns'] == NS_MAIN:
        # Do something for mainspace results
    else:
        # Do something for other namespaces
```

## Exceptions
api.py defines 2 exceptions

###  WikiError
WikiError is the base class for most of the exceptions in wikitools, except for APIError.

#### UserBlocked
UserBlocked is a subclass of WikiError, raised if trying to do a write query (edit, move, etc) and your user account or IP address is blocked.

## Static variables
`wiki.VERSION` - wiki.py contains a global variable for the wikitools version string. 
