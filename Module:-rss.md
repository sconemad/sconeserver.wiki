The RSS module provides a simple [RSS/Atom web feed](http://en.wikipedia.org/wiki/Web_feed) client for SconeSite. This can be used to include up-to-date syndicated content from another site within your site.

# Compatibility
The module supports most popular XML-based web feed formats, including:

- RSS 0.91
- RSS 2.0
- Atom 1.0

# SconeScript Interface
In addition to the standard module interface, it also has the following:

## Properties

Name | Type | Descripion
-- | -- | --
feeds | List of Feed | List of defined RSS Feeds

## Methods

### add ( name : String, url : String ) [Admin]
Add a new feed. Parameter name is used to refer to the feed, and url is the url to use to fetch the the XML data for the feed.

### remove ( name : String ) [Admin]
Remove the feed identified by name.

### refresh ( ) [Trusted]
Force all feeds to be reloaded.