# preAMP

**WARNING:** This project is still experimental. DO NOT USE IN PRODUCTION

**Question:** Can you create an [AMP-powered](https://www.ampproject.org/) site without giving up on valid HTML content?

1. No. AMP dictates that your pages must replace some valid HTML tags with AMP-specified custom-elements. 

2. Yes, if you use browser-scripting to pre-process your valid HTML into AMP-HTML before it can be handled by the AMP engine. 

preAMP runs in the browser to translate HTML markup into AMP-HTML. 
In particular, it converts HTML elements which represent embedded-content - `<img>`, `<video>`, etc - 
into the equivalent AMP elements - `<amp-img>`, `<amp-video>`, etc - 
[before the associated resources are downloaded](./Defeating-the-preloader). 

This allows pages to be delivered as plain-old-semantic-HTML 
which is rendered as-is when scripting is disabled (or blocked 
or if the AMP engine is unsupported by the browser). 

**WARNING:** Converting the page to AMP-HTML in the browser doesn't mean it will have Google's seal of approval. 

## Rationale

One of the primary goals of AMP-HTML is to speed up the web. 
Yet [testing](./AMP-Performance) indicates that AMP-HTML is is usually slower than the equivalent static HTML. 
This is almost certainly due to the requirement to download AMP scripts before the page can be rendered. 

On pages that use web-fonts AMP-HTML can conditionally offer a marginal improvement in some browsers, 
but this occasional advantage will be reversed when browsers prioritize resources better (IE seems to do best in this regard). 

Still, if your pages are only static HTML you probably aren't interested in AMP anyway. 

AMP's significance is in the co-ordination and prioritizing of network-access and embedding of script-driven resources. 
This should typically make the loading and rendering of the **current** page *better*, more orderly. It may even make it faster. But the big potential win is in prerendering. If the browser knows that some pages are lazy-loading then it could prerender several at once. Or a search-engine could prerender several pages in hidden iframes so they appear instantly when you use the offered quick-view feature. 

Prerendering is also the big potential win for the preamp project, but in a slightly different way. 
Pages within the same scope are assumed to have the same stylesheets so navigating between them can be implemented with AJAX and `history.pushState` - no new browsing-context required. 
(The navigation is similar to the way [Turbolinks](https://github.com/turbolinks/turbolinks) works.) 
This allows a significant number of pages to be speculatively prefetched and preprocessed (and prerendered when I work out how to make the AMP engine do that) without incurring the overhead of a new window. 

## Demos

On supported browsers with scripting enabled these demos will be rendered under control of the AMP-engine. 
Otherwise they will be rendered as static-HTML.  
In either case the embedded content - images and videos - should display.

- [Unmodified Voice-of-America news site served via proxy](http://voanews.meekostuff.net/)
    This site is a good demo of the speculative prerendering performed by preamp. 
    <small>Actually this isn't a static-HTML site originally</small>
- [Modified AMP promo page](http://playground.meekostuff.net/amp/preamp.ampproject.org/)
- [Modified BBC news item](http://playground.meekostuff.net/amp/preamp.bbc.com/)

## See also

- [Installation](https://github.com/meekostuff/preamp/#installation)
- [Quick start](https://github.com/meekostuff/preamp/#quick-start)
- [preAMP HTML](./preAMP-HTML)
- [Samples](./Samples)
- [Is AMP valid?](./AMP-Validity)
- [Is AMP fast?](./AMP-Performance)  
- [Defeating the preloader](./Defeating-the-preloader)
