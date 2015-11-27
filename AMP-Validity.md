# Is AMP-HTML valid HTML?

#### No. Validators complain.

But validators get updated.

#### No. AMP-HTML custom-elements aren't in the HTML spec.

But HTML is designed to be tolerant of unknown elements. 
And custom-elements may be referenced by the spec 
[in the future](http://www.w3.org/standards/techs/components#w3c_all). 

#### No. AMP-HTML creates [new unprefixed attributes](https://github.com/ampproject/amphtml/blob/master/spec/amp-html-layout.md#placeholder) on HTML elements.

This is a problem. 

#### No. AMP-HTML requires the replacement of well-known elements for embedded content links with custom-elements. 

This is ok if the custom-elements contain content which represents the resource. 

> By default a custom tag has no special meaning at all. It represents its children.  
> <cite>[Custom Element Semantics](http://www.w3.org/TR/custom-elements/#semantics)</cite>

For example:

    <amp-img src="image.jpg" alt="Image description">
        <a rel="embed image" href="image.jpg">Image descriptions</a>
    </amp-img>

This is still useful if the AMP-engine isn't available.

OTOH, a lot of embedded media is gratuitous or at best tangential to the primary content. 
You could argue that it is a *good thing* that this type of resource link has no default meaning. 

### No. In practice semantic issues are an afterthought as long as "it looks ok in my browser". 

This is a problem, but it could easily be addressed by **requiring** content-embedding AMP-elements to retrieve their source URL from a descendant hyperlink element. 

#### No. In five years Google will probably have abandoned AMP.

Don't use AMP-HTML as the canonical rendering for your pages. 

#### Maybe. If you can get short-term value out it and no-one complains then don't worry.

Ultimately, the markup a content-generator creates is their choice. 
