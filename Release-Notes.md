## 1.1 Release Notes

### Version 0.1.0
:date: November 01, 2018

#### New
- Create and host contests

-----

### Version 0.0.19
:date: October 22, 2018

#### New
- :repeat: Resteemed indicator in the user profile

#### Fixed/Changed
- Improved notifications :bell: 
- Better feeds :newspaper: 

-----

### Version 0.0.18
:date: October 16, 2018

#### New
- Explore tab for posts (superset of curated posts and posts by your following)
- All posts are shown in user profile section :bust_in_silhouette: and not just the ones created on the 1Ramp app

-----

### Version 0.0.17
:date: October 08, 2018

#### Fixed/Changed
- Fix crash issues :bug: detected in v0.0.16
- User event reporting made reliable
- Improve notification redirects :bell: 

-----

### Version 0.0.16
:date: October 02, 2018

#### New
- Push Notifications :bell: 
- Resource Credits :moneybag: Information (HF 20)
- New Profile UI :bust_in_silhouette:

#### Fixed/Changed
- Username autocomplete in transfer page :currency_exchange: 

-----

### Version 0.0.15 - Revision 1 and 2
:date: September 25, 2018

#### New
- Updated app design (new icon set) :art:
- Feature to delegate steem power :zap: 
- In-app back navigation
- List of users who rated :star: a post
- Voting percentage of upvotes :+1: 
- Power up/down warning :warning: messages

#### Fixed/Changed
- Username autocomplete feature in transfer page

-----

### Version 0.0.14

#### New
- 1Ramp CTA appended to post footers
- Revoke access token before logging out :negative_squared_cross_mark:
- 'Help' section in app :sos: 
- Power up/down :zap: 
- Transfer Steem and SBD :currency_exchange: 
- Refresh feed on first launch :rocket: and update the cache
- Show network connectivity :zap: on homepage
- Suggest usernames on typing :keyboard: on transfers page

#### Fixed/Changed
- Profile crash :bug: 
- Regex match for URL :link: 
- Apply checks :heavy_check_mark: on items before delete (comments or upvotes on posts)
- App crash when inserting horizontal line below image :bug: 
- Use https for YouTube embedded videos :cinema:
- Wallet crash :bug: 
- Profile/cover image upload :arrow_up: 
- Add logout when token is expired 
- Editor crash :bug: 
- Show alert :question: before post delete  
- Default message for unregistered users :busts_in_silhouette: 
- Image upload cancellation when image is removed before uploading :arrow_up: 

#### Removed
- HapRamp promo text from view :beach_umbrella: 
- Blank page on discarding share
- Auto-open Keyboard :keyboard: on search page

-----

### Version 0.0.13
:date: September 05, 2018'

#### New
- Pull down (swipe) to refresh profile page :bust_in_silhouette: 
- Serve dynamic image resolution (based of network speed) :zap: 
- Links in detailed view will load in webview :link: 
- Option to delete post :no_entry: 
- Pagination of feeds :page_with_curl: 
- Lazy loading to ‘new on 1Ramp’ section :sleeping: 
- Lazy loading to user profile :sleeping: 
- Nested replies (reply on comment) :arrow_heading_down: 
- Cache user community posts :floppy_disk: 
- Cache user feed :floppy_disk: 
- New view for detailed comments (nested comments, ratings on comment, and payout value)
- Migrate user search to new database
- 1Ramp will show up in share dialogue for images and text

##### Fixed/Changed
- Crash due to null cache :bug: 
- Photo flicker in profile section
- Image rotation on upload :framed_picture: 
- Images don’t load :framed_picture: 
- Show payout value based on cashout time :money_with_wings: 
- New data source for feed
- Datasource of comments
- Datasource of community
- Datasource of wallet
- Community selection :busts_in_silhouette: 
- Title on post details page
- Redundant posts on profile page 
- Reputation score calculation :100: 


#### Removed
- HapRamp hashtag from detailed view
- Major code cleanup

-----

### Version 0.0.11
:date: August 18, 2018

#### New
- Switch to production server
- Show list of followers and following in user profile

#### Fixed/Changed
- Progress message :email: while publishing content changed
- Show share dialog every time the user wants to share
- Weblogin crash :bug: 
- Refactored preference name to ignore last login

-----

### Version 0.0.10
:date: August 15, 2018

#### New
- Feature to edit (add/remove) communities

#### Fixed/Changed
- Improved hashtag :hash: retrieval and validation login
- Increase timeout :timer_clock: for image upload and added retry
- Optimize profile update URL for SteemConnect, change hints in profile edit form
- Sync last post creation time from Steeem
- Priority of loading last post creation time
- Wallet crash issue :bug: 
- Typo in followers/following
- 'Edit Community' was visible on others profiles :bug: 
- Profile crash due to no following data
- User search issue with capital letters
- Items in transaction history view overlaps

-----

### Version 0.0.9
:date: August 13, 2018

#### Fixed/Changed
- New users were able to onboard without selecting communities
- Double :hash: before tags appeared in posts (##tag)
- App crash on uploading photos from Google Photos app
- Markdown image links were showing up in detailed view of posts/blogs.
- App fails to validate sign in :bug: 
- Regex for matching hashtags from post body

-----

### Version 0.0.8
:date: August 12, 2018

#### New
- Change App logo and name (HapRamp is now 1Ramp)
- Users can edit communities (add or remove) :pencil2: 
- Prompt users on creating a new post within 5 minutes of creating a post :warning: 
- Add live :hash: hashtag viewer in post creation editor

#### Fixed/Changed
- App crash :bug: when switching to community without feed (empty community crash)
- Steem Dollars :dollar: and Steem 24 hour volume not visible in wallet 

-----

### Version 0.0.7 
:date: August 10, 2018

#### New
Si- n up using SteemConnect / Sign in / Logout
- Write blogs
- Write posts (upload image, text posts, or image+text)
- Include hashtags :hash:
- General feed loading
- Curated feed loading
- Follow/unfollow :busts_in_silhouette: 
- Search
- Rate post :star: 
- Comment on a post
- Onboarding pages
- Submit feedback button in settings
- Earning in Steem Dollars (SBD) is visible on posts :dollar: 
- Share post outside HapRamp

#### Fixed/Changed
- Crash on onboarding page
- Share Content

#### Removed
- Unused dependency
