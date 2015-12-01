# preAMP HTML

preAMP preprocesses HTML pages into AMP-HTML, which is then inserted into a viewer-page. 
This preprocessing only occurs if the AMP-engine is supported in the current browsing context,
otherwise the HTML page will be displayed as-is. 

This guide provides recommendations for generating the HTML page and a reference for HTML to AMP-HTML conversion.

**WARNING: preAMP is experimental. DO NOT use in production.**
*However, the pages and sites that follow this guide should work well with or without preAMP.*

## Recommendations

- The AMP engine provides the rich UI and the viewer-page provides the advanced styling -  
    the HTML page is just primary content.
- Think of your HTML page as a minimum-viable page - robustness through simplicity.
- Only add the bare minimum of auxiliary content - the rest can be lazy-loaded.
- Make the page accessible by using semantic HTML rather than ARIA.
- Don't use javascript (except for the preAMP boot-script).
- Use minimal styling.
    + A single-column layout is most likely to work on every device.
    + Don't worry about responsive layout.
- **Always** use `@preload="none"` on `<video>`, `<audio>`.
- For non-essential images, videos, popular-links, etc 
    consider using 
    
        <a rel="embed image|video|content" href="...">
    or 
    
        <link rel="embed image|video|content" href="...">
    instead of, for example 
    
        <img src="...">
    This will be lazy-loaded if the AMP-environment installs, 
    and will be a hyperlink (manual downloading) if it doesn't. 

## AMP-HTML targets

preAMP translate specific HTML to AMP-HTML.  
The [Preprocessing](https://github.com/meekostuff/preamp#preprocessing) section in the project's README 
lists AMP-HTML elements and what HTML elements are translated to them.  

The following are UNIMPLEMENTED IDEAS unless otherwise noted.

### `<amp-img>`

The current implementation translates `<img src="..">` and `<a rel="embed image" href="...">`.

Possible alternatives:

- `<picture>`: Find the most appropriate child `<source>` and map it to `<amp-img>`
- `<object>`: Must use an unsupported object type. 

### `<amp-video>`

The current implementation translates `<video src="..">` and `<a rel="embed video" href="...">`.

Possible alternatives:

- `<object>`: Must use an unsupported object type. 

### `<amp-carousel>`

The current implementation translates `<marquee>` which is the approximate semantic equivalent, 
but this reduces the accessibility and validity of the HTML page.

Possible alternatives:

- ???
- `<aside><ul><li><details/></li><li><details/></li></ul></aside>`:  
    This might be the semantic equivalent of a typical use-case.
- `<aside><figure/><figure/></aside>`:  
    Or this.

### `<amp-fit-text>`

Not currently implemented. 

Possible alternatives:
- `<font size="auto">` ??
    This would be the approximate semantic equivalent, but wouldn't be recommended markup.
