Some things to test after an update:

* Select option: _"Press the icon in the toolbar to toggle comment visibility..."_
  * Go to a [site that's in downloaded list](https://meta.stackexchange.com/questions/336526/stack-overflow-is-doing-me-ongoing-harm-its-time-to-fix-it)
    * Comments initially disabled
    * Toggling works
  * Go to a [site that's not in downloaded list](https://www.youtube.com/watch?v=bl5TUw7sUBs)
    * Comments initially disabled
    * Toggling works
  * Clear the user whitelist and blacklist, and go to a [site that's blocked by default selector](https://grantwinney.com/about/)
  * Add `^https://grantwinney\.com/` to personal whitelist and refresh _(should override default selector)_
  * Add `^https://grantwinney\.com/; #comments, #hyvor-talk-view` to personal blacklist _(should override personal whitelist)_
  * 
