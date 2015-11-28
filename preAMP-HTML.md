# preAMP HTML

preAMP preprocesses HTML pages into AMP-HTML pages. 

This page provides recommendations for generating the HTML page and a reference for HTML to AMP-HTML conversion.

**WARNING: preAMP is experimental. DO NOT use in production.**
*However, the pages and sites that work with preAMP should work well without preAMP.*

## Recommendations

- The AMP engine is expected to provide the rich UI - the HTML page isn't. 
- Think of your HTML page as a minimum-viable page - robustness through simplicity.
- Only add the bare minimum of auxiliary content - the rest can be lazy-loaded.
- Make the page accessible by using semantic HTML rather than ARIA.
- Don't use javascript.
- Use minimal styling.
    + A single-column layout is most likely to work on every device.
    + Don't worry about responsive layout.


## AMP-HTML targets

preAMP translate specific HTML to AMP-HTML.  
This section lists the AMP-HTML elements and what HTML elements are translated to them.  

**WARN:** Expect this section to change / expand.

### `<amp-img src="image.ext">`

- `<img src="image.ext">`: all attributes copied. 

**UNIMPLEMENTED IDEAS:** 

- `<a rel="embed image" href="image.ext">`: all attributes copied.  `.textContent` -> `@alt`. `@data-width`, `@data-height`??
- `<object>` ??

### `<amp-video>`

- `<video>`: all attributes copied.
    Always set `@preload="none"`.

**UNIMPLEMENTED IDEAS:** 

- `<a rel="embed video" href="image.ext">`: all attributes copied.  `.textContent` -> `@alt`. `@data-width`, `@data-height`??
- `<object>` ??

### `<amp-carousel>`

- `<marquee>`: all attributes copied.
    In some situations `<marquee>` can implement an approximation to carousels (but not on Chrome).  
    But in general this isn't recommended markup. Use an alternative when one becomes available.

**UNIMPLEMENTED IDEAS:** 

- `<object>` ??

### `<amp-fit-text>`

**UNIMPLEMENTED IDEAS:** 

- `<font size="auto">` ??
