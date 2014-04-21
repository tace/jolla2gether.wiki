Jolla Together release notes

## Next release
* Settings page added first with 2 settings:
  * "Space used for question title" with options of 1 or 2 lines 
  * "Swipe back from to questions list" with options of Disabled (Default) and Enabled.
* possible todos from [[Roadmap|Roadmap]]

## 0.0.10
* Settings page added with 3 settings:
  * "Space used for question title" with options of 1 or 2 lines 
  * "Swipe back from to questions list" with options of Disabled (Default) and Enabled.
  * Keep/Reset existing search criteria on user's all questions page
* Context menu (long press list item) added to all list views (Users list, Questions list) having menu options
  * "Copy url" 
    * Url address copied to system clipboard to use in any other app (twitter, email etc.) 
  * "All <user>'s questions" 
    * Opens all questions of given user. Within this new page own search criteria can be used and it's not affecting to search criteria of "main" question list 
* Copy url option added also to webview pull down menu


## 0.0.9
* ReleaseDate in github: *24.03.2014*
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

## 0.0.7
* Added pulldown menu item to open page in Sailfish default browser 
* Release notes link added to About page
* Page swiping disabled in webview. Only pulldown menu to go back to questions/users. According to user feedback on JollaStore.
* Quick up/down icon (FancyScoller) changed to transparent color to unify it other Sailfish apps. See [[Issue2|https://github.com/tace/jolla2gether/issues/2]]

## 0.0.6
* First release published to Jolla Store
