# Background
There are two kinds of bookmarklet actions:
* Bookmarking web pages and tagging them
* Stashing web URLs with comments -- multiple comments per URL<br/>

# Installing Bookmarklets in a Browser
The process is simple, though it can be confusing. The game is simply to open your browser's Bookmarks Manager and figure out how to add a "new page". When you get there, you need to enter two items:
* A name for the "page"
* A javascript snippet which gives the browser instructions to convey information from the page being viewed back to the Meteor4BacksideServlet server.<br/>

**Note**: You must be authenticated at the Meteor4BacksideServlet portal and using the same browser for bookmarking. If not authenticated, the server will send you to the login page, and you must then back up to the page and try again.<br/>

## Bookmarklet for Bookmarking Web Pages with Tags

This javascript code shows the form of a bookmarklet for bookmarking:<br/>
<pre>
javascript:location.href='http://server:port/tago/bm/'+encodeURIComponent(location.href)+'/'+encodeURIComponent(document.title)
</pre><br/>
where:<br/>
* "server" is the domain of the server, say, "http://example.com/" or even "localhost" for testing<br/>
* "port" is the server port, typically blank (no value) if he server runs on port 80; Meteor apps out of the box run on port 3000


## Bookmarklet for Stashing Web URLs with Comments

Here is the javascript for stashing:<br/>
<pre>
javascript:location.href='http://server:port/tago/stash/'+encodeURIComponent(location.href)
</pre>