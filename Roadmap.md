Here's simple roadmap and possible further development ideas for jolla2gether app.

### Details page for questions
When selecting question from list, open first page for quickly view more details for the question. Page would contain following infos: 
* title (in list view even this can be clipped)
* question text
* tags
* icon/text if question is closed
* buttons: 
  * open (webview) 
  * open in browser (native)
  * see all questions of user <xxx>(author of the question) (user pic as button)
  * Copy URL to clipboard
  * vote up/down (system icons)
  * follow (system icon)
  * (share fb/twitter)? (system icon)

Implemention of vote and follow buttons requires some javascript magic as it's not supported by the API.

### Tags page

Not supported by API, needs javascript etc. stuff. Would be nice to be possible to click tag which would list questions with that tag.

### Possibility to save own Search/Filter/Sorting criteria
User's own saved search options to fast access always same "lists"  

### Followed questions list to MyQuestionsPage
If possible to implement (not supported by API). At least possible to direct browser/webview.

### Release notes page on startup
Show release notes page (changes in this release) when starting the app, but just on the first time starting the app.

### User search improvement 
API does not support searching users, try to implement with webview to get needed infos to normal listview when searching users.

What about add release notes under about newpage?
