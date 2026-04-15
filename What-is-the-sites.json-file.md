The sites.json file holds all the [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) that should be applied to sites.

* The "sites" key defines selectors for individual sites.
  * For a given domain, subdomains should be listed first. (i.e. blog.example.com)
  * The domain by itself should come after any subdomains (i.e. example.com), since it'll be treated as a catch-all for any URL not matching one of the subdomains.
  * If all subdomains use the same selectors for their comments (such as stackoverflow), then listing just the domain is enough.
* The "catchall_selectors" key defines selectors that apply to any site that isn't in the "sites" block. _(more on that below)_
* The "excluded_selectors" key defines a few selectors that _shouldn't_ be hidden, mostly for sites that show programming language code blocks that include comments in the code samples.
* The "excluded_sites" defines a few sites for which blocking comments pretty much breaks the site.

# Blocked commenting systems

Many sites use one of the widespread commenting systems, like Disqus. There's no point in defining the same elements for sites over and over again, so the "catchall_selectors" block handles the most common use-cases. If a site _needs_ to be handled individually, it gets added to the "sites" block.

## Automattic

```
.o2-display-comments-toggle, .o2-post-comments, .o2-post-comment-controls
```

## Discourse

```
#discourse-comments
```

## Disqus

```
#disqus_thread, #disqus_thread > iframe
```

## Facebook

```
.fb-comments
```

## Giscus

```
.gsc-comments, .giscus-frame
```

## Hyvor Talk

```
#hyvor-talk-view
```

## Kinja

[Let's talk about The A.V. Club switching to Kinja](https://www.avclub.com/let-s-talk-about-the-a-v-club-switching-to-kinja-1798264810)

> Kinja is a publishing and commenting platform originally built by and for Gizmodo Media Group. It’s what Jezebel, Deadspin, Lifehacker, Gizmodo, and the other GMG publications use.

```
.js_comments-iframe, a[data-ga='[[\"Permalink meta\",\"Comment count click\"]]'], #replies
```

## Livefyre

```
.commentlist
```

## Medium

_(and blogs running on their platform)_

```
.responsesStreamWrapper
```

## Spot.IM (OpenWeb)

```
#spotim-specific, #spotIm-conversations-module-wrapper, .spot-im-comments
```

## Vuukle

```
#vuukle-comments
```

## WordPress

```
#comments, #respond, .comments, .respond
```