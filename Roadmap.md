Here's simple roadmap and possible further development ideas for jolla2gether app.

### My questions
Implement userId pick in login. This allows listing user's own questions.
* **STATUS:** Started and partly done

### Closed icon on questions list
Show some small icon to indicate if question is closed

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

### Show questions of selected user on usersPage
On Users listview selecting a user gives an option to to list user's questions.

### Add ignored tags to Search
On search page add also possibility to add ignored tags. Again API does not support this but it could be implemented dynamically (as closed questions currently) in question list.

Question would not be shown on list if containing ignored tag (even if same tag given in searched tags).

### More usable Search/Filter/Sorting
Maybe combine them all to one page to make it more efficient/quicker

### Possibility to save own Search/Filter/Sorting criteria
User's own saved search options to fast access always same "lists"  

### Followed questions list to MyQuestionsPage
If possible to implement (not supported by API). At least possible to direct browser/webview.

### Release notes page on startup
Show release notes page (changes in this release) when starting the app, but just on the first time starting the app.

What about add release notes under about newpage?

### Application settings page
Implement settings page to include e.g.
* backNavigation enabled/disabled on webview (as there are users wanting it work differently). Using the whole Webview should be minimized when "details page for questions" is implemented.
* Choose questions list format (one line, multiple lines) 