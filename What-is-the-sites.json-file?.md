The sites.json file holds all the [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) that should be applied to sites.

* The "sites" key defines selectors for individual sites.
* The "catchall_selectors" key defines selectors that apply to any site that isn't in the "sites" block. _(more on that below)_
* The "excluded_selectors" key defines a few selectors that _shouldn't_ be hidden, mostly for sites that show programming language code blocks that include comments in the code samples.
* The "excluded_sites" defines a few sites for which blocking comments pretty much breaks the site.

# Which commenting systems are blocked?

Many sites use one of the widespread commenting systems, like Disqus. There's no point in defining the same elements for sites over and over again, so the "catchall_selectors" block handles the most common use-cases. If a site _needs_ to be handled individually, it gets added to the "sites" block.

Which commenting systems do some of the catchall selectors represent?

## Automattic

- .o2-display-comments-toggle
- .o2-post-comments
- .o2-post-comment-controls

## Discourse

- #discourse-comments

## Disqus

- #disqus_thread
- #disqus_thread > iframe

## Facebook

- .fb-comments

## Hyvor Talk

- #hyvor-talk-view

## Livefyre

- .commentlist

## Medium

_(and blogs running on their platform)_

- .responsesStreamWrapper

## Spot.IM (OpenWeb)

- #spotim-specific
- #spotIm-conversations-module-wrapper
- .spot-im-comments

## Vuukle

- #vuukle-comments

## WordPress / Misc

- #comments, #respond
- .comments, .respond
