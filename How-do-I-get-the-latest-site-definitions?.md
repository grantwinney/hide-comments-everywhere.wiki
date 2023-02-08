A few things can kick off a check to see if there are new site definitions and retrieve updates.

This means retrieving the version.json file first, and comparing the version number to what's stored locally, and then retrieving the sites.json file if it appears an update is available.

## Missing Site Definitions

* When the extension is first installed, or
* When the definitions are wiped out of storage for some reason, or
* When the "Delete Definitions" button has been clicked, wiping out storage.

![image](https://user-images.githubusercontent.com/1354059/217647991-b1d0305e-bdc8-401b-be80-5be54cb28e18.png)

## Manually, via the Options page

Go into the Options page and press the "Update Definitions" button. If there's a new version or the definitions are missing locally, they'll be retrieved.

![image](https://user-images.githubusercontent.com/1354059/217648431-73d341e2-7300-4c78-a956-180529e015a0.png)

## Automatic Daily Update

[Once a day](https://github.com/grantwinney/hide-comments-everywhere/blob/master/source/js/background.js#L9), the extension checks for new definitions on its own.