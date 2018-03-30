Jolla Together release notes

## 0.19
ReleaseDate in github: *30.03.2018*

* Fixed Lapuanjoki Qt 5.6.3 bug: https://github.com/tace/jolla2gether/issues/12
* Added hint animation to login page to make it more clear how to login.
* Swiping back from Webview now happens only if in the left edge of the Webview page (even if zoomed in)
* Fixed Opening links on jolla2gether app from AnswerPage: https://github.com/tace/jolla2gether/issues/11
* Fixed questionlist sizing problem when using different font sizes with Tablet
* Fixed badges visibility on first page (previously not all user's badges was shown)

## 0.18
ReleaseDate in github: *27.09.2015*

* Added basic TOHKBD support including:
    * On any page exit with ***Esc***
    * On any page ***Arrow up/down*** to browse lists or move on page
    * On pages having lists ***Enter*** to select list item
    * On pages where search applicable ***Ctrl+f*** to open search (Questions, Users and page search on questionview page.)
    * On first page: ***Ctrl+q*** to open Questions page
    * On first page: ***Ctrl+u*** to open Users page
    * On first page: ***Ctrl+s*** to open Settings page
* Sorting added for comments/answers
* Comments and answers separated to own sections and answer opened to own page (with related comments)
* Performance improvements for loading comments/answers, no more stuck of app as loaded in background
* New look of voting/follow buttons, to be usable in Jolla tablet also
* Bigger Like button for comments to be usable in Jolla Tablet also
* Timestamp bugfix for answers and comments section. Time was shown 2 hours (timezone) in future causing e.g. time missing from latest answers/comments (as duration would have been negative).
* General timestamp bugfix for time duration times. Number of days value was calculated wrongly for over year old timestamps.
* Return to first page after login even if swipe back from webview is disabled in settings
* Fixed bug on loading questions when any client side filter enabled (closed,answered,ignored tag) and too many questions filtered leaving too few questions in view which prevents loading more pages.
* Fixed tags visibility in search criteria and removed group number from cover
* Improved user search to list search results to list view to enable asking of users questions.
* Fixed notification text when pressing vote button to vote down when already voted down.
* Fixed votingUP button position in landscape mode (not anymore overlapping with user picture)
* QuestionList index updated (title show with hightlight color) also if context menu actions selected for the question.
* [closed][answered] text added also to opened question page
* Added prevention (info banner) of voting own posts question/answer/comment

## 0.15
ReleaseDate in github: *21.12.2014*

* Webview problems in Update10 (login/voting/loading answers etc.). Added clearing of the webview cache, because Qt 5.2 WebView chokes on caches from older Qt versions.
* Fix: Comments and answers timestamps are show again. (Qt5.2 problem in update10 https://bugreports.qt-project.org/browse/QTBUG-38011): 
* Improved TJC links detection, also links without last slash picked.
* Allowed all orientiations of link dialog page and centered picture


## 0.14
ReleaseDate in github: *30.11.2014*

* Answers voting added
* Comments upvoting added
* User picture shown for answers + country flag if available
* Accepted answer shown with green icon
* Question author can accept/un-accept answers by clicking accept answer button
* Follow/Unfollow toggle button (favorite icon) added to question view page
* Followed questions listing added to questions page
* Text search added on question view page (pull down menu)
* Now also images are clickable links in question/answer/comment text
* Added "Copy to clipboard" and "Save image to gallery" (for images) options for clickable links (Canvas bug correction needed from Jolla)
* TJC links can be now opened with jolla2gether app
* Added tags to be shown also in question list (configurable in settings weather shown or not)
* Added thin separator line between questions in question list (configurable in settings weather shown or not)
* Time presentation in question list, answers and comments and users page simplified. Shown year, month, day, hour, min but only 2 of them according to time amount. This saves space in UI and makes it more easier to read.
* Times (Asked/Updated) in question view page changed to actual date and time instead of duration values used e.g. in question list.
* Removed rectangle borders from question list / question view page stats to simplify look. As there is also now tags presented with rectangles. Also made more space between stats trying to make UI more readable and better looking again.
* Time and stats(votes/answers/views) text color changed to secondary color to make question title to show better
* Moved votes stats in question view page between voting buttons. 
* Reordered stats to VIEWS, ANSWERS, VOTES both on question list and question view page.
* Tags rectangle rounded a bit
* Fixed bug: Images with tooltip given did not show on question view page. Now fixed, see e.g. https://together.jolla.com/question/52550/text-field-and-keyboard-on-focus/
* Added support for SVG images
* BugFix: Voting asked to login (even if logged in) for the first question opened after app start. Now fixed!
* Increased size of voting buttons a bit and added more spacing between them.
* Added "Refresh" pulldown menu option to webview
* Fix/improvement: User login information fetched now already on first page so user can go directly to "my questions" without neeeding first visit some question. In other words the notification "Please login..." is now show only when it's really needed i.e. user is not logged in.
* First page look changed, login status shown and user's own pic show if logged in
* User's/My questions page changed: Added filter author/answered and also all questions loaded to get question count correct. This feature may be changed in future as number of questions raises too high to load all in the SilicaListView. Now some users has already ~200 own questions and also answered questions...
* Avatar picture are now again show correctly. Fixed by Jolla in together server side API + small change accordingly to app.

#### Known issues
* Saving pictures to gallery may crash the app with Sailfish versions <= v1.0.8.21 Tahkalampi. Jolla has fixed this in Uitukka version.
* Answers/Comments loading does not work questions having more than 10 answers. I.e.
    * Not all answers/comments data (Answer user pic, vote counts etc.) are loaded.
    * Voting such answer/comment does not work. 

## 0.13
ReleaseDate in github: *26.07.2014*

* Added settings for font size
  * Question list title font size
  * Question view page text font size
  * Question view page answers and comments section text font size

## 0.12
ReleaseDate in github: *29.06.2014*

* Answers and comments now also shown on questionViewpage. Together RSS feed used as askbot API does not support answers and comments.
* Added voting buttons (up-vote/down-vote) to question viewpage
* BugFix: Not all imagelinks was correctly generated to questionViewpage, now all pics are shown
* BugFix: User's question list shows questions as double
* BugFix: Refresh from cover dublicates listed questions 
* BugFix: "Tags" string now shown also when only ignored tags in the search 
* Removed Quick scrollers from all pages as Sailfish latest update supports it by default.
* Cover picture added
* Improved Users picture quality by adjusting avatar url to same size as in qml so qml do not need the scale it.
* Increased the size of user picture on Users page.

## 0.11
ReleaseDate in github: *02.06.2014*

* Added new "question view page" to open question for quick reading. 
* Added Search/Filter indication whenever any search criteria active
* Shortcut to Reset Search/Filter criteria added to pulldown menu whenever search criteria is active 
* Added "Back in webview" pulldown menu option to enable browsing back in webview history 
* Search/Filter page changed to Dialog page to make it more Sailfish way. Accept search criteria by clicking left.
* Settings page changed to Dialog to make it more Sailfish way.
* User's sorting page changed to Dialog to make it more Sailfish way.
* User's search page changed to Dialog to make it more Sailfish way.

## 0.10
ReleaseDate in github: *23.04.2014*
* Settings page added with 3 settings:
  * "Space used for question title" with options of 1 or 2 lines 
  * "Swipe back to questions list" in webview with options of Disabled (Default) and Enabled.
  * Keep/Reset existing search criteria on user's all questions page
* Context menu (long press list item) added to all list views (Users list, Questions list) having menu options
  * "Copy url" 
    * Url address copied to system clipboard to use in any other app (twitter, email etc.) 
  * "All user's questions" 
    * Opens all questions of the author of that question. Within this new page own search criteria can be used and it's not affecting to search criteria of "main" question list 
* Copy url option added also to webview pull down menu


## 0.9
ReleaseDate in github: *24.03.2014*
* User's own questions page/list added to questions page. For now lists all questions (authored and answered) by that user
* Combined Filter/Sort/Search questions pages to one page to make it easier and faster to make searches
* Added ignored tags search to search page
* Added up/down scroller (FancyScroller) for webview also to make it easier to browse up for pulldownmenu
* [closed] and [answered] prefix text added to closed questions title in questions list
* Question list title shows 2 lines of text (later added behind settings)
* Fixed webview re-attach when user visits Jolla notification view and comes back to jolla2gether app
* If webview was left open and returning back to jolla2gether app, webview now loaded back (previously app returned to question/user list). (Later added behind settings)
* Fixed bug: Refresh action on cover page made duplicated items to question view. Noticed when creating search criteria which limited questions list to just few questions.
* Added warning text to AboutPage about being carefull with webview, since some users have been accidentally deleting own questions when using webview.
* All pages of application now supports landscape mode
* Fixed bug where webview left attached in some pages when moving app to background (fixes power consumption)

## 0.7
* Added pulldown menu item to open page in Sailfish default browser 
* Release notes link added to About page
* Page swiping disabled in webview. Only pulldown menu to go back to questions/users. According to user feedback on JollaStore.
* Quick up/down icon (FancyScoller) changed to transparent color to unify it other Sailfish apps. See [[Issue2|https://github.com/tace/jolla2gether/issues/2]]

## 0.6
* First release published to Jolla Store