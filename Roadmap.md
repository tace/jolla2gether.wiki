Here's simple roadmap and possible further development ideas for jolla2gether app.

#### Answering and commenting from the app directly
Currently writing answer or comment must be done in webview only.

#### Show users own question and answered question sections on My questions page
Currently just all questions are listed same way in listview no matter if question is asked by the user or answered by the user. 

#### Collect tags for search on question view page
By clicking tags. Would open new page where tags could be marked as 
  * "collected" for later use (one could collect tags from multiple questions and then go for making search)
  * include now to search criteria 

#### Tags page
Would list all tags of jolla2gether and one could search tags and collect them to be included to search criteria.
Not supported by API, needs javascript etc. stuff. Would be nice to be possible to click tag which would list questions with that tag.

#### Favorite tags
Any tags could be marked as favorite tag and then it would be saved to database to be used always when using jolla2gether. Favorite tags could be included to search criteria.

#### Followed questions page
Would list all questions user is following (requires login).
If possible to implement (not supported by API). Needs javascript on webview tricks.

#### Possibility to save own Search/Filter/Sorting criteria
User's own saved search options to fast access always same "lists". Own searches would be saved to database to be available always.

#### User search improvement 
API does not support searching users, try to implement with webview to get needed infos to normal listview when searching users.

#### Sorting answers/comments (newest/oldest first) on question view page
Now they are in order oldest comment/answer first.

#### Improved first page of app
Show info already on first page and use buttons to access other pages instead of pull down menu.

#### Make user login already on app start
Currently "My questions" cannot be accessed as a first action as login information only fetched when some of the question is opened (or login page)

#### Release notes page on startup
Show release notes page (changes in this release) when starting the app, but just on the first time starting the app.

#### Text selection to clipboard from any text 
