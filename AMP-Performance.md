# Is AMP fast?

Comparison of a [clone](http://playground.meekostuff.net/amp/www.ampproject.org/) of [AMP's promo page](https://www.ampproject.org/) and a [modified version](http://playground.meekostuff.net/amp/static.ampproject.org/) which uses only HTML. 
**NOTE:** This is probably not particularly representative of news content. A better example might be [a BBC news-piece](http://www.bbc.co.uk/news/amp/34857015) which contains a few images.

Testing was done with with [WebPageTest](http://www.webpagetest.org/).
Results vary depending on browser and connection speed, also random variation probably due to server load and network load.
Conclusions will also depend on whether you are focusing on content being visible or page being full loaded. 
Naturally these tests don't measure the responsiveness of the page to scrolling. 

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
