### AboutPage `/about`

* NavigationBar
* Large Favicon/Logo
* Introduction statement: Purpose, Mission, etc.
* Feature presentations
  * GIF/Video of list creation
  * GIF/Video of list completion
  * GIF/Video of HomePage
 
### LoginFormPage `/login`

* NavigationBar
* Login Form
  * Credentials: Email or Username
  * Password
  * Login button
    * redirects to ProfilePage
  * Demo User button
    * redirects to ProfilePage

### SignupFormPage `/signup`

* NavigationBar
* Signup Form
  * Email
  * Username
  * Name
  * Bio
  * Image URL
  * Public or Private
  * Password
  * Confirm Password
  * Signup button
    * redirects to ProfilePage

### ProfilePage `/:username`

* NavigationBar
* Header
  * Image
  * Username
  * Button
    * If on my own Profile, Edit Profile button
      * redirects to EditProfilePage
    * If on user that I follow's Profile, Following button
      * opens FollowModal
    * If on public or private user's Profile, Follow button
      * opens FollowModal
  * \# of Lists
  * \# of Followers
    * opens UserListModal
  * \# of Following
    * opens UserListModal
  * Name
  * Bio
* ListTiles of user (if public or following)
  * If private, show "This Account is Private / Follow to see their lists."
  * If on my own Profile, and there are no lists, show Create My First List button
    * redirects to CreateListPage

### HomePage `/`

* NavigationBar
* FollowingBar
* ListTiles for users that I follow

### CreateListPage `/lists/new`

* NavigationBar
* Create List Form
  * Caption
  * Image URL
  * Title + Text Editor
  * List Items + Text Editor
  * Completion Style + Text Editor
  * Post button
    * redirects to ListPage
  * Cancel button
    * redirects to ProfilePage

### ListPage `/lists/:list_id`

* NavigationBar
* List
  * If own list, allow toggle completion of list items
* Image + Username
  * redirects to ProfilePage
* Settings icon (if own list)
  * opens ListSettingsModal
* Username + Caption
  * redirects to ProfilePage
* Username + Comment
  * redirects to ProfilePage
  * Edit Comment button (if own comment)
    * opens EditCommentModal
  * Delete Comment button (if own comment or own list)
    * opens DeleteCommentModal
* Like icon
* Comment icon
* \# of Likes
  * opens UserListModal
* Comment Form
  * Add a comment...

### EditListPage `/lists/:list_id/edit`

* NavigationBar
* Edit List Form
  * Caption
  * Image URL
  * Title + Text Editor
  * List Items + Text Editor
    * disable/read only list items text
  * Completion Style + Text Editor
  * Save button
    * redirects to ListPage
  * Cancel button
    * redirects to ProfilePage

### EditProfilePage `/:username/edit`

* NavigationBar
* Edit User Form
  * Username
  * Name
  * Bio
  * Image URL
  * Public or Private
  * Save button
    * redirects to ProfilePage
  * Cancel button
    * redirects to ProfilePage

### ExplorePage `/explore`

* NavigationBar
* ListTiles for public users that I do not follow

### NavigationBar

* If logged in (left-side)
  * KeepingUp icon
    * redirects to HomePage
  * Home icon
    * redirects to HomePage
  * Explore icon
    * redirects to ExplorePage
  * Create icon
    * redirect to CreateListPage
  * Profile icon/image
    * redirects to ProfilePage
  * Menu icon
    * opens ProfileButton
* If logged out (top)
  * KeepingUp icon + title
    * redirects to AboutPage
  * Login button
    * redirects to LoginPage
  * Signup button 
    * redirects to SignupPage

### ProfileButton

* Settings button
  * redirects to EditProfilePage
* Logout button
  * redirects to AboutPage

### FollowingBar

* First: own Image + Username
  * redirects to ProfilePage
* Rest: Image + Username of following
  * redirects to ProfilePage

### ListTile

* If on HomePage or ExplorePage
  * Image + Username
    * redirects to ProfilePage
  * List
  * Like icon
  * Comment icon
    * redirects to ListPage
  * \# of Likes
    * opens UserListModal
  * Username + Caption
    * redirects to ProfilePage
  * Comment Form
    * Add a comment...
* If on ProfilePage
  * List only
    * redirects to ListPage
  * on hover: \# of Likes, \# of Comments

### ListSettingsModal

* Delete button
  * opens DeleteListModal
* Edit button
  * redirects to EditListPage
* (later) Hide like count button
* Cancel button
  * closes modal

### DeleteListModal

* Delete list?
* Are you sure you want to delete this list?
* Delete button
  * redirects to ProfilePage
* Cancel button
  * closes modal

### UserListModal

* Title
* Image + Username + Name
  * redirects to ProfilePage
* If own followers list, show Remove button
  * opens FollowModal
* If following, show Following button
  * opens FollowModal
* If not following, show Follow button
  * opens FollowModal

### FollowModal

* Image + Username
* If following, show "Unfollow?"
* If not following, show "Follow?"
* If removing a follower, show "Remove follower?"
* Cancel button
  * closes modal

### EditCommentModal

* Edit Comment Form
* Save button
  * redirects to ListPage
* Cancel button
  * closes modal

### DeleteCommentModal

* Delete comment?
* Are you sure you want to delete this comment?
* Delete button
  * redirects to ListPage
* Cancel button
  * closes modal



