# Is AMP fast?

Comparison of page loading performance on mobile for AMP pages and equivalent static HTML pages.

**NOTE:** Whether comparing AMP to static HTML is fair - or 
what such a comparison says about AMP being fast or not - 
is for the reader to decide.  
**WARNING:** This is still a work in progress.

## Context

AMP-HTML is static-HTML with [a few restrictions](https://github.com/ampproject/amphtml/blob/master/spec/amp-html-format.md#html-tags) 
and the requirement to replace embedded-content resource-links with AMP custom elements. 
For example, `<img>` is not permitted and must be replaced with `<amp-img>`. 
Similarly `<video>` must be replace with `<amp-video>`. 

The justification for this is reducing the time until the content of the page can be consumed by the user. 

> Predictable performance is a key design goal for AMP HTML. Primarily we are aiming at reducing the time until the content of a page can be consumed / used by the user. In concrete terms this means that:
>
> - HTTP requests necessary to render and fully layout the document should be minimized.
> - Resources such as images or ads should only be downloaded if they are likely to be seen by the user.
> - Browsers should be able to calculate the space needed by every resource on the page without fetching that resource.
>
> <cite>[AMP-HTML Performance](https://github.com/ampproject/amphtml/blob/master/spec/amp-html-format.md#performance)</cite>

But is there actually a performance boost? How does it compare to regular static HTML? 
There are a few scenarios to consider.

1. **Scripting disabled; landing page:**  
    AMP pages will not download images or videos, so you would expect them to be faster, 
    all-the-more because images aren't competing with stylesheets and fonts for bandwidth.  
    AMP-pages should also consume less memory. 

2. **Scripting disabled; non-landing page:**  
    Same as #1, except that stylesheets and fonts will (typically) already be in cache, 
    so both options will seem reasonably fast.  

3. **AMP-scripts install successfully; landing-page:**  
    AMP-pages will be hidden until AMP-scripts load, execute, conditionally wait on fonts, and perform relayout.  
    Static-HTML-pages will be downloading images in parallel with stylesheets and fonts.  
    A comparison will probably depend on font-loading and fallback behavior and how much bandwidth is required for images. 

4. **AMP-scripts install successfully; non-landing-page:**  
    Because stylesheets and fonts (and scripts) are already in cache, both options will seem reasonably fast.  
    Static-HTML-pages will download images up-front. 

5. **AMP-scripts unavailable or fail or browser not supported; landing-page:**  
    Currently an AMP-page will not display at all. 

6. **AMP-scripts unavailable or fail or browser not supported; non-landing-page:**  
    Same as #5

This investigation is mostly concerned with scenario #3 
because #1, #2, #5, #6 are arguably failure modes of AMP, and 
because there are already options for making non-landing-pages fast on modern browsers when scripting is available. 
(Even lazy-loading of images is trivial if using AJAX with `history.pushState`.) 


## Methodology

For each AMP page: 

1. Clone the page to a test server. This is the AMP test page.
2. Copy the clone and modify the copy to remove all scripts, and replace all AMP markup with valid HTML.  
    For example, `<amp-img src="img.png"></amp-img>` becomes `<img src="img.png" />`.  
    For any `<video>` set `@preload="none"`.  
    This is the static HTML page.  
    (**TODO:** How to handle other AMP markup?)  
3. Use [WebPageTest](http://www.webpagetest.org/) to run a few loading performance evaluations on different mobile devices using a 3G connection - `"Mobile 3G (1.6Mbps/768Kbps 300ms RTT)"`.  
    Discard **slow** outliers.  
    (**TODO:** Why just this connection type?)  
4. For the remaining evaluations click on the "Filmstrip view". Record the page URL.  
    (**TODO:**  Find out how long WebPageTest result pages are retained.)
5. The page-usable-time is the time of the first frame in the filmstrip with readable text (usually marked as 98-100%).  
    (**TODO:** Why not some other metric instead / also?)
6. The network-waterfall is important context to the result and for discussion.  
    **TODO:** Should this be part of methodology? 

**NOTE:** This methodology doesn't compare UI or scrolling "snapiness" of loaded or loading pages. 


## Expectations

AMP pages are hidden at least until the AMP scripts have downloaded, executed, stalled on any critical resources and performed some initial page-layout calculations. 

Naively one would expect that the page-usable-time for AMP pages is **greater than** that for equivalent static pages by *at least* the download time of the AMP scripts. 

The only anticipated scenario where AMP pages might approach the page-usable-time of static HTML pages is on browsers which don't render text until external fonts download. 


## Results

Tests were run from "Dulles, VA" with a *regular* 3G connection using  
- Chrome on Nexus 5
- Safari iOS9 on iPhone 6
- Chrome on Motorola G
- Firefox (presumably on desktop)
- IE11 (presumably on desktop)


### A news article

Comparison of a [clone](http://playground.meekostuff.net/amp/amp.bbc.com/) of a [AMPed BBC news article](http://www.bbc.com/news/amp/34857015) and a [modified version](http://playground.meekostuff.net/amp/static.bbc.com/) which uses only HTML.  
**This page DOES NOT have web-fonts.**


                      | Using AMP | Using Static HTML
----------------------|-----------|------------------------------
Nexus 5 - Chrome - 3G | [3.5s][amp-bbc-nexus5-chrome-3g-run2], [3.5s][amp-bbc-nexus5-chrome-3g-run3] | [1.5s][bbc-nexus5-chrome-3g-run1], [2.0s][bbc-nexus5-chrome-3g-run2], [1.5s][bbc-nexus5-chrome-3g-run3]
iPhone 6 iOS 9 - 3G   | [3.0s][amp-bbc-iphone6-safari-3g-run2], [3.0s][amp-bbc-iphone6-safari-3g-run3], [3.5s][amp-bbc-iphone6-safari-3g-run5] | [2.0s][bbc-iphone6-safari-3g-run1], [1.5s][bbc-iphone6-safari-3g-run2], [2.0s][bbc-iphone6-safari-3g-run3]


[amp-bbc-nexus5-chrome-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151123_4J_CYB-r%3A2-c%3A0&thumbSize=200&ival=500&end=full
[amp-bbc-nexus5-chrome-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151123_4J_CYB-r%3A3-c%3A0&thumbSize=200&ival=500&end=full

[bbc-nexus5-chrome-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151123_Y9_D48-r%3A1-c%3A0&thumbSize=200&ival=500&end=full
[bbc-nexus5-chrome-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151123_Y9_D48-r%3A2-c%3A0&thumbSize=200&ival=500&end=full
[bbc-nexus5-chrome-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151123_Y9_D48-r%3A3-c%3A0&thumbSize=200&ival=500&end=full

[amp-bbc-iphone6-safari-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151122_5P_TFY-r%3A2-c%3A0&thumbSize=200&ival=500&end=full
[amp-bbc-iphone6-safari-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151123_EN_4C6-r%3A3-c%3A0&thumbSize=200&ival=500&end=full
[amp-bbc-iphone6-safari-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151123_EN_4C6-r%3A5-c%3A0&thumbSize=200&ival=500&end=full

[bbc-iphone6-safari-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151120_SH_13QZ-r%3A1-c%3A0&thumbSize=200&ival=500&end=full
[bbc-iphone6-safari-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151120_SH_13QZ-r%3A2-c%3A0&thumbSize=200&ival=500&end=full
[bbc-iphone6-safari-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151120_SH_13QZ-r%3A3-c%3A0&thumbSize=200&ival=500&end=full

### The AMP promo page

Comparison of a [clone](http://playground.meekostuff.net/amp/www.ampproject.org/) of [AMP's promo page](https://www.ampproject.org/) and a [modified version](http://playground.meekostuff.net/amp/static.ampproject.org/) which uses only HTML.  
The AMP promo page has a slide-show of gratuitous images which are autoplayed when visible. 
In the modified page this slide-show is only loaded on demand. 
In this testing the slide-show images are not loaded for either page.  
**This page DOES have web-fonts.**


                      | Using AMP | Using Static HTML
----------------------|-----------|------------------------------
Nexus 5 - Chrome - 3G | [3.5s][amp-ampproject-nexus5-chrome-3g-run2], [4.5s][amp-ampproject-nexus5-chrome-3g-run3] | [3.5s][ampproject-nexus5-chrome-3g-run1], [2.5s][ampproject-nexus5-chrome-3g-run2], [2.0s][ampproject-nexus5-chrome-3g-run3]
iPhone 6 iOS 9 - 3G   | [4.5s][amp-ampproject-iphone6-safari-3g-run1], [4.0s][amp-ampproject-iphone6-safari-3g-run2], [4.0s][amp-ampproject-iphone6-safari-3g-run3] | [4.5s][ampproject-iphone6-safari-3g-run1], [3.5s][ampproject-iphone6-safari-3g-run2], [4.5s][ampproject-iphone6-safari-3g-run3]
Motorola G - Chrome - 3G | [5.5s][amp-ampproject-motorolag-3g-run1], [5.5s][amp-ampproject-motorolag-3g-run2], [5.0s][amp-ampproject-motorolag-3g-run3], [5.0s][amp-ampproject-motorolag-3g-run4], [6.0s][amp-ampproject-motorolag-3g-run5] | [4.5s][ampproject-motorolag-3g-run1], [6.0s][ampproject-motorolag-3g-run2], [6.0s][ampproject-motorolag-3g-run3], [5.5s][ampproject-motorolag-3g-run4], [5.5s][ampproject-motorolag-3g-run5]
Firefox - 3G          | [4.0s][amp-ampproject-firefox-3g-run1], [4.0s][amp-ampproject-firefox-3g-run2], [4.5s][amp-ampproject-firefox-3g-run3], [4.0s][amp-ampproject-firefox-3g-run4], [3.5s][amp-ampproject-firefox-3g-run5] | [5.0s][ampproject-firefox-3g-run1], [4.5s][ampproject-firefox-3g-run2], [5.0s][ampproject-firefox-3g-run3], [5.0s][ampproject-firefox-3g-run4], [4.0s][ampproject-firefox-3g-run5]
IE11 - 3G             | [8.0s][amp-ampproject-ie11-3g-run1], [6.5s][amp-ampproject-ie11-3g-run2], [6.5s][amp-ampproject-ie11-3g-run3], [6.0s][amp-ampproject-ie11-3g-run4], [7.5s][amp-ampproject-ie11-3g-run5] | [2.5s][ampproject-ie11-3g-run1], [2.5s][ampproject-ie11-3g-run2], [2.5s][ampproject-ie11-3g-run3], [3.0s][ampproject-ie11-3g-run4], [2.5s][ampproject-ie11-3g-run5]

[amp-ampproject-nexus5-chrome-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151119_SK_55A-r%3A2-c%3A0&thumbSize=200&ival=500&end=full 
[amp-ampproject-nexus5-chrome-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151119_SK_55A-r%3A3-c%3A0&thumbSize=200&ival=500&end=full 

[ampproject-nexus5-chrome-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A1-c%3A0&thumbSize=200&ival=500&end=full 
[ampproject-nexus5-chrome-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A2-c%3A0&thumbSize=200&ival=500&end=full 
[ampproject-nexus5-chrome-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A3-c%3A0&thumbSize=200&ival=500&end=full

[amp-ampproject-iphone6-safari-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151120_08_13TV-r%3A1-c%3A0&thumbSize=200&ival=500&end=full 
[amp-ampproject-iphone6-safari-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151120_08_13TV-r%3A2-c%3A0&thumbSize=200&ival=500&end=full 
[amp-ampproject-iphone6-safari-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151120_08_13TV-r%3A3-c%3A0&thumbSize=200&ival=500&end=full 

[ampproject-iphone6-safari-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151120_WP_14JV-r%3A1-c%3A0&thumbSize=200&ival=500&end=full 
[ampproject-iphone6-safari-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151120_WP_14JV-r%3A2-c%3A0&thumbSize=200&ival=500&end=full 
[ampproject-iphone6-safari-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151120_WP_14JV-r%3A3-c%3A0&thumbSize=200&ival=500&end=full

[amp-ampproject-motorolag-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151125_15_CG6-r:1-c:0&ival=500&end=full "Run1 - 5.5s"
[amp-ampproject-motorolag-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151125_15_CG6-r:2-c:0&ival=500&end=full "Run2 - 5.5s"
[amp-ampproject-motorolag-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151125_15_CG6-r:3-c:0&ival=500&end=full "Run3 - 5.0s"
[amp-ampproject-motorolag-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151125_15_CG6-r:4-c:0&ival=500&end=full "Run4 - 5.0s"
[amp-ampproject-motorolag-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151125_15_CG6-r:5-c:0&ival=500&end=full "Run5 - 6.0s"

[ampproject-motorolag-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151125_QF_CGH-r:1-c:0&ival=500&end=full "Run1 - 4.5s"
[ampproject-motorolag-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151125_QF_CGH-r:2-c:0&ival=500&end=full "Run2 - 6.0s"
[ampproject-motorolag-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151125_QF_CGH-r:3-c:0&ival=500&end=full "Run3 - 6.0s"
[ampproject-motorolag-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151125_QF_CGH-r:4-c:0&ival=500&end=full "Run4 - 5.5s"
[ampproject-motorolag-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151125_QF_CGH-r:5-c:0&ival=500&end=full "Run5 - 5.5s"

[amp-ampproject-firefox-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151125_NE_HSE-r:1-c:0&ival=500&end=full "Run1 - 4.0s"
[amp-ampproject-firefox-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151125_NE_HSE-r:2-c:0&ival=500&end=full "Run2 - 4.0s"
[amp-ampproject-firefox-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151125_NE_HSE-r:3-c:0&ival=500&end=full "Run3 - 4.5s"
[amp-ampproject-firefox-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151125_NE_HSE-r:4-c:0&ival=500&end=full "Run4 - 4.0s"
[amp-ampproject-firefox-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151125_NE_HSE-r:5-c:0&ival=500&end=full "Run5 - 3.5s"

[ampproject-firefox-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151125_YH_HS0-r:1-c:0&ival=500&end=full "Run1 - 5.0s"
[ampproject-firefox-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151125_YH_HS0-r:2-c:0&ival=500&end=full "Run2 - 4.5s"
[ampproject-firefox-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151125_YH_HS0-r:3-c:0&ival=500&end=full "Run3 - 5.0s"
[ampproject-firefox-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151125_YH_HS0-r:4-c:0&ival=500&end=full "Run4 - 5.0s"
[ampproject-firefox-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151125_YH_HS0-r:5-c:0&ival=500&end=full "Run5 - 4.0s"

[amp-ampproject-ie11-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151126_WG_2ZT-r:1-c:0&ival=500&end=full "Run1 - 8.0s"
[amp-ampproject-ie11-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151126_WG_2ZT-r:2-c:0&ival=500&end=full "Run2 - 6.5s"
[amp-ampproject-ie11-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151126_WG_2ZT-r:3-c:0&ival=500&end=full "Run3 - 6.5s"
[amp-ampproject-ie11-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151126_WG_2ZT-r:4-c:0&ival=500&end=full "Run4 - 6.0s"
[amp-ampproject-ie11-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151126_WG_2ZT-r:5-c:0&ival=500&end=full "Run5 - 7.5s"

[ampproject-ie11-3g-run1]: http://www.webpagetest.org/video/compare.php?tests=151126_59_316-r:1-c:0&ival=500&end=full "Run1 - 2.5s"
[ampproject-ie11-3g-run2]: http://www.webpagetest.org/video/compare.php?tests=151126_59_316-r:2-c:0&ival=500&end=full "Run2 - 2.5s"
[ampproject-ie11-3g-run3]: http://www.webpagetest.org/video/compare.php?tests=151126_59_316-r:3-c:0&ival=500&end=full "Run3 - 2.5s"
[ampproject-ie11-3g-run4]: http://www.webpagetest.org/video/compare.php?tests=151126_59_316-r:4-c:0&ival=500&end=full "Run4 - 3.0s"
[ampproject-ie11-3g-run5]: http://www.webpagetest.org/video/compare.php?tests=151126_59_316-r:5-c:0&ival=500&end=full "Run5 - 2.5s"

(**TODO:** test more browsers, devices, connection-types)

## Discussion

**Disclaimer:** *You should question these results. Visit the test-pages and get a gut-feel for their performance. (Don't forget to clear the browser cache before switching pages.) Do your own performance evaluations with WebPageTest and other tools. Question the methodology. Be skeptical of the conclusions.*

### How representative are WebPageTest results?

The results seem slower than testing on my (slow) machine with a throttled network. 
Could this be because the sessions are video-recorded, or the behavior of the internet proxy?

If the results are a bit slow, does it matter? 
Are the relative comparisons still valid?

### Expectations confirmed

Although the results vary depending on browser and also exhibit random variation probably due to server load and network load, in general they confirm the expectation that AMP-HTML on the landing-page will typically be slower to reach usability than the equivalent static-HTML. 

One (not unexpected) [scenario](http://www.webpagetest.org/video/compare.php?tests=151120_WP_14JV-r%3A1-c%3A0&thumbSize=200&ival=500&end=full) where this might not always be the case is on browsers (Safari, Chrome, Firefox?) where text that is styled with external fonts is not rendered with a fallback font while waiting for the font-download to complete. On static-HTML pages image-downloading could be in contention with font-downloading. 

Although this scenario is not unexpected, it is still an area where browsers should do better. 
If it's worth waiting 3 seconds before rendering with a fallback-font, then it's **essential** to prioritize web-font downloads over other resources. 

<small> What is a surprising is that the text-rendering on Safari [seems to not always occur immediately after the fonts have downloaded](http://www.webpagetest.org/video/compare.php?tests=151120_WP_14JV-r%3A3-c%3A0&thumbSize=200&ival=500&end=full). </small>

### AMP is detrimental on IE11

IE11 seems to use fallback-fonts while downloading web-fonts. This allows it to be easily the "best" performing browser on static-HTML pages in this testing. (If IE11 didn't have this behavior then it might be level pegging with the best of the rest.)

But the performance of the AMP engine on IE11 seems to significantly slower on IE11. 

AMP doesn't even support IE11, but is this the same on Edge? On Windows Mobile?

### Advantage of up-front image loading

One advantage of static-HTML pages - at least the pages tested here - is that after the initial burst of network activity all the images are downloaded. This guarantees they will be displayed immediately the page is scrolled to their position. The AMP engine (currently) will download all the images anyway, just spaced out. AMP's behavior is (probably) also sub-optimal for mobile power-consumption. ( There must come a point, however, where the required download weight of images on a page means some sort of lazy-loading is desirable. Preferably with some user control. )

### Advantage of script controlled image loading

One potential advantage (not illustrated in these test pages) is that the page author could "embed" a very large, high-resolution image file, like so 

    <amp-img src="very-large-image.jpg"></amp-img>

and the AMP-engine could rewrite the URL so the image is served from a different server and rescaled to optimimum size, such as 

    <amp-img src="very-large-image.jpg">
        <img src="https://image-server.com/customer-code-here/very-large-image-resized-to-400x300.png" />
    </amp-img>

### Browsers should copy AMP's resource prioritizing

The most surprising observation is that some browsers don't seem to prioritize resource loading at all. 

In my testing, IE was the only browser that both prioritized web-fonts over images *and* 
[staggered image requests](http://www.webpagetest.org/video/compare.php?tests=151125_ST_3VS-r%3A1-c%3A0&thumbSize=200&ival=500&end=full).  
(**TODO:** Couldn't reproduce this on my local IE. Does WebPageTest have special config? Is this an IE behavior when going through a proxy?)  
IE also used a fallback font while waiting for the web-font to download. 

Chrome seemed to prioritize [web-fonts over images](http://www.webpagetest.org/video/compare.php?tests=151125_VN_5BT-r%3A1-c%3A0&thumbSize=200&ival=500&end=full) (although not as effectively as IE), 
while Safari and Firefox seemed to implement no prioritization between resources.


## Conclusion

For pages that don't use web-fonts, AMP-HTML will typically take *longer* to reach a usable state than the equivalent static-HTML. 

The situation for pages with web-fonts needs to be investigated more.  
Surprisingly, browsers that won't render text with a fallback-font don't prioritize web-fonts above other resources. 
IE seems to have the most appropriate network-prioritization. 
