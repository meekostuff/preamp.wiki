# HOWTO prevent preloading of embedded content in the browser


## Context

AMP-HTML disallows HTML elements which embed content - `<img>`, `<video>`, `<audio>`, `<iframe>`, etc -
because it wants that content to download in a controlled manner. 
Instead, AMP pages must use custom-element equivalents - `<amp-img>`, `<amp-video>`, etc.
This restriction means those resources are completely unavailable to the end-user if the AMP engine isn't available. 

**Is there a way that browser-scripting could prevent the browser from parsing these HTML elements?**

It is trivial for a (synchronous) script to prevent the browser from parsing the current page. 
Simply write a `<plaintext>` tag into the document during page load, something like the following.

    <script>
    document.write('<plaintext style="display: none;">');
    </script>

This results in a `<plaintext>` element in the DOM directly after the `<script>`. 
The `<plaintext>` element will not be displayed, and contains the remainder of the document's markup as it's `textContent`. The markup can be parsed with `DOMParser.parseFromString(textContent, 'text/html')` - or equivalent methods of creating an inert DOM - and then modified to replace media elements before inserting into the page view. 

On older browsers (IIRC Firefox-3, Safari-4, Chrome-7, IE-7) this will also  prevent the resources from downloading. 
But on contemporary browsers the resources will still download, even if the element never ends up in the page.  
**TODO:** Link to a test page.  
This is due to the browser [preloader](http://andydavies.me/blog/2013/10/22/how-the-browser-pre-loader-makes-pages-load-faster/). 

**Is there a way that browser-scripting could prevent the browser from automatically downloading the content associated with these HTML elements?**

## 0. Replace or disable the elements when generating the page

This is what AMP requires, but there are alternatives using just HTML. 
For example, `<video>` has a `preload` attribute which can be set to `"none"`

    <video preload="none">...</video>

Images can be replaced with meaningful markup. For instance

    <img src="...">
can be replaced with 

    <a rel="embed image" href="...">Image description</a>
which is useful even if browser-scripting fails. 


## 1. Rewrite the document

Replacing the current browsing context with a new one will halt the preloader. 
One way to achieve this is with

    document.open('text/html', 'replace');
    document.write(modified_markup);
    document.close();

[Mobify](https://mobifyjs.com) 
[combine this method with `<plaintext>` insertion](https://hacks.mozilla.org/2013/03/capturing-improving-performance-of-the-adaptive-web/)
although it does have [issues on Firefox](https://github.com/mobify/mobifyjs/issues/121). 

The biggest problem with this approach is that an unhandled script error results in a blank page. 


## 2. Replace the document

Another way to replace the browsing context is a javascript redirect to another page, such as

    location.replace(viewer_page_url);

The viewer page can determine the landing-page with `document.referrer` and load it with XMLHttpRequest which DOES NOT load embedded content.  
**TODO:** Notes on waiting for DOMContentLoaded plus appropriate caching or sessionStorage to ensure the XHR is "instant"

The address-bar URL can be pointed back to the landing-page with `history.replaceState()`. 
This means that the viewer-page and landing-page must satisfy same-site restrictions. 
Older browsers which do not support this `history.replaceState` MUST be treated as if scripting is disabled. 

The biggest problem with this approach is that you can't be certain the viewer-page exists without loading the page. 

This approach also has the problem that an unhandled script error results in a blank page.


## 10. Browsers could provide a way to disable the preloader. 

There would be no need for any of these solutions (including AMP) 
if browsers hadn't switched on preloading without providing a way to switch it off. 


## 11. Service Worker

Service Workers could be used to either:

- rewrite the page before browser even starts parsing (like #1 but better)
- redirect to a viewer page that is not only precached, 
    but also has all its stylesheets, fonts, scripts, etc precached (like #2 but better).

The biggest issue with this option is that a service-worker won't be ready the first time someone visits a site.

And, of course, not all browsers implement Service Worker. Yet.