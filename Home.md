# preAMP

**WARNING:** This project is still experimental. DO NOT USE IN PRODUCTION

**Question:** Can you create an [AMP-powered](https://www.ampproject.org/) site without giving up on valid HTML content?

1. No. AMP dictates that your pages must replace some valid HTML tags with AMP-specified custom-elements. 

2. Yes, if you use browser-scripting to pre-process your valid HTML into AMP-HTML before it can be handled by the AMP engine. 

preAMP runs in the browser to translate HTML markup into AMP-HTML. 
In particular, it converts HTML elements which represent embedded-content - `<img>`, `<video>`, etc - 
into the equivalent AMP elements - `<amp-img>`, `<amp-video>`, etc - 
before the associated resources are downloaded. 

This allows pages to be delivered as plain-old-semantic-HTML 
which is rendered as-is when scripting is disabled or blocked or the AMP engine is unsupported by the browser. 

**WARNING:** Converting the page to AMP-HTML in the browser doesn't mean it will have Google's seal of approval. 

## Demos

On supported browsers with scripting enabled these demos will be rendered under control of the AMP-engine. 
Otherwise they will be rendered as static-HTML.  
In either case the embedded content - images and videos - should display.

- [Unmodified Voice-of-America news site served via proxy](http://voanews.meekostuff.net/)
- [Modified AMP promo page](http://playground.meekostuff.net/amp/preamp.ampproject.org/)
- [Modified BBC news item](http://playground.meekostuff.net/amp/preamp.bbc.com/)

## See also

- [Installation](https://github.com/meekostuff/preamp/#installation)
- [Quick start](https://github.com/meekostuff/preamp/#quick-start)
- [preAMP HTML](preAMP-HTML)
- [Samples](Samples)
- [Is AMP valid?](AMP-Validity)
- [Is AMP fast?](AMP-Performance)  
- [Defeating the preloader](Defeating-the-preloader)
