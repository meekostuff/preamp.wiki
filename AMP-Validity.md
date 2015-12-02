# Is AMP-HTML valid HTML?

#### No. Validators complain.

But validators get updated.

#### No. AMP-HTML custom-elements aren't in the HTML spec.

But HTML is designed to be tolerant of unknown elements. 
And custom-elements *might* be acknowledged by the spec 
[in the future](http://www.w3.org/standards/techs/components#w3c_all).  

#### No. AMP-HTML creates [new HTML attributes](https://github.com/ampproject/amphtml/blob/master/spec/amp-html-layout.md#placeholder) on HTML elements.

This is a problem. 

#### No. AMP-HTML requires the custom-elements for embedded content. 

This is ok if the custom-element contains content which represents its resource. 

> By default a custom tag has no special meaning at all. It represents its children.  
> <cite>[Custom Element Semantics](http://www.w3.org/TR/custom-elements/#semantics)</cite>

For example:

    <amp-img src="image.jpg" alt="Image description">
        <a rel="embed image" href="image.jpg">Image descriptions</a>
    </amp-img>

This is still useful if the AMP-engine isn't available.

OTOH, a lot of embedded media is gratuitous or at best tangential to the primary content. 
You could argue that it is a *good thing* that these resource links aren't marked up with HTML.

#### No. In practice semantic issues are an afterthought as long as "it looks ok in my browser". 

This is a problem. 
But for core-elements it could be addressed by **requiring** content-embedding AMP-elements to retrieve their source URL from a descendant hyperlink element. For example:

    <amp-img>
        <a href="image.jpg">Image descriptions</a>
    </amp-img>

This wouldn't help with vendor-supplied custom elements which replace "link-by-URL" with "link-by-reference", 
such as

    <amp-twitter data-tweetid="585110598171631616"></amp-twitter>

#### No. In five years Google will probably have abandoned AMP.

AMP-HTML is an alternative static-HTML. There won't be anything it could do that browsers could not.  
So the useful features of AMP will be incorporated into mainstream browsers. 
And the bad ideas - like web-site specific custom-elements - will (eventually) be stigmatized. 
In five years probably no-one will be arguing that AMP-HTML is valid HTML.  

So don't use AMP-HTML in the canonical document for your pages. 

#### Maybe. If you can get short-term value out it and no-one complains then don't worry.

Ultimately, the markup a content-generator creates is their choice. 
