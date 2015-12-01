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
- For non-essential embedded content - images, videos, popular-links, etc - 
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
This section lists the AMP-HTML elements and what HTML elements are translated to them.  

**WARN:** Expect this section to change / expand.

### `<amp-img src="image.ext">`

- `<img src="image.ext">`: all attributes copied. 
- `<a rel="embed image" href="image.ext">`: all attributes copied.  `.textContent` -> `@alt`. 

**UNIMPLEMENTED IDEAS:** 

- `<object>`: Use an inert object tag??

### `<amp-video>`

- `<video>`: all attributes copied.
    Always set `@preload="none"`.

**UNIMPLEMENTED IDEAS:** 

- `<a rel="embed video" href="image.ext">`: all attributes copied.  `.textContent` -> `@alt`. `@data-width`, `@data-height`??
- `<object>`: use an inert object tag??

### `<amp-carousel>`

- `<marquee>`: all attributes copied.
    In some situations `<marquee>` can implement an approximation to carousels (but not on Chrome).  
    But in general this isn't recommended markup. Use an alternative when one becomes available.

**UNIMPLEMENTED IDEAS:** 

- `<object>` ??

### `<amp-fit-text>`

**UNIMPLEMENTED IDEAS:** 

- `<font size="auto">` ??
    This would be the approximate semantic equivalent, but wouldn't be recommended markup.

