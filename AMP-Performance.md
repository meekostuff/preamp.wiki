# Is AMP fast?

Comparison of page loading performance on mobile for AMP pages and equivalent static HTML pages.

## Methodology

For each AMP page: 

1. Clone the page to a test server. This is the AMP test page.
2. Copy the clone and modify the copy to remove all scripts, and replace all AMP markup with valid HTML.
    For example, `<amp-img src="img.png"></amp-img>` becomes `<img src="img.png" />`.
    This is the static HTML page.
3. Use [WebPageTest](http://www.webpagetest.org/) to run a few loading performance evaluations on different mobile devices using a 3G connection - `"Mobile 3G (1.6Mbps/768Kbps 300ms RTT)"`.
    Discard **slow** outliers.
4. For the faster (or fastest) evaluations click on the "Filmstrip view". Record the page URL.  
   **TODO:**  Find out how long WebPageTest result pages are retained.
5. The page-usable-time is the time of the first frame in the filmstrip with readable text (usually marked as 98-100%).  
    **TODO:** Why not some other metric instead / also?
6. The network-waterfall is important context to the result and for discussion. 
    **TODO:** Should this be part of methodology? 

**NOTE:** This methodology doesn't UI or scrolling performance of loaded or loading pages. 


## Expectations

AMP pages are hidden at least until the AMP scripts have downloaded, executed, stalled on any critical resources and performed some initial page-layout calculations. 

Naively one would expect that the page-usable-time for AMP pages is **greater than** that for static pages by *at least* the download time of the AMP scripts. 

The only anticipated scenario where AMP pages might approach the page-usable-time of static HTML pages is on browsers which don't render text until external fonts download (Safari). 


## Results

Results vary depending on browser and connection speed, also random variation probably due to server load and network load.
Conclusions will also depend on whether you are focusing on content being visible or page being full loaded. 
Naturally these tests don't measure the responsiveness of the page to scrolling. 


**NOTE:** This is probably not particularly representative of news content. A better example might be [a BBC news-piece](http://www.bbc.co.uk/news/amp/34857015) which contains a few images.

Comparison of a [clone](http://playground.meekostuff.net/amp/www.ampproject.org/) of [AMP's promo page](https://www.ampproject.org/) and a [modified version](http://playground.meekostuff.net/amp/static.ampproject.org/) which uses only HTML. 


Some results from testing with Chrome on a Nexus-5 with a 3G connection assuming empty cache. 

Using AMP:
- [Run1](http://www.webpagetest.org/video/compare.php?tests=151119_SK_55A-r%3A1-c%3A0&thumbSize=200&ival=500&end=full) 8.5s 
- [Run2](http://www.webpagetest.org/video/compare.php?tests=151119_SK_55A-r%3A2-c%3A0&thumbSize=200&ival=500&end=full) 3.5s
- [Run3](http://www.webpagetest.org/video/compare.php?tests=151119_SK_55A-r%3A3-c%3A0&thumbSize=200&ival=500&end=full) 
4.5s

Using Static HTML:
- [Run1](http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A1-c%3A0&thumbSize=200&ival=500&end=full) 3.5s
- [Run2](http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A2-c%3A0&thumbSize=200&ival=500&end=full) 
2.5s
- [Run3](http://www.webpagetest.org/video/compare.php?tests=151119_KE_54X-r%3A3-c%3A0&thumbSize=200&ival=500&end=full) 2.0s
