Some things to test after changing code:

* Wipe out all local settings for the addon, to start with a clean slate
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
* Deselect the same option, and try all the above again
* Add a site to the whitelist via the popup
* Submit a site to be blocked via the popup
* Submit the blacklist from the Options page
