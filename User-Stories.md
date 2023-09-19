## Users

### Sign Up

* As an unregistered user, I want to sign up for an account via a signup form.
* When I'm on the `/signup` page:
  * I can enter my email, username, name, bio, and preferred password on a clearly laid out form.
  * I can upload an image to set as my profile picture on the same form.
  * I can set my profile as public or private on the same form.
  * I want the website to log me in upon successful completion of the sign-up form and be redirected to my Profile Page.
* When I enter invalid data on the sign-up form:
  * I want the website to inform me of the validations I failed to pass.

### Log in

* As a registered user, I want to log in to the website via a login form.
* When I'm on the `/login` page:
  * I can enter my credentials (email or username) and password on a clearly laid out form.
  * I want the website to log me in upon successful completion of the login form and be redirected to my Profile Page.
* When I enter invalid data on the login form:
  * I want the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered user, I want an easy-to-find and clear button on the `/login` page to allow me to visit the site as a guest without needing to sign up.
* When I'm on the `/login` page:
  * I can click on a Demo User button to log me in and allow me access as a normal user.

### Edit Profile

* As a logged in user, I want to edit my account information via a form.
* When I'm on the `/:user_id/edit` page:
  * I can enter a new username, name, and bio on a clearly laid out form.
  * I can upload a new image to set as my profile picture on the same form.
  * I can set my profile as public or private on the same form.
  * I want the website to redirect to my Profile Page upon successful completion of the form.
* When I enter invalid data on the form:
  * I want the website to inform me of the validations I failed to pass.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button inside the profile button's dropdown menu.
* When I'm on any page:
  * I can log out of my account and be redirected to the About Page.

## Lists

### Creating Lists

* As a logged in user, I want to create, style, and post a list.
* When I'm on the `/lists/new` page:
  * I can enter a title and caption for my list.
  * I can upload an image to set as the background image of my list.
  * I can enter items for my list.
  * I can customize the style of the title and list items inside of text editors.

### Viewing Lists

* As a logged in user, I want to see the lists of users I follow.
* When I'm on the `/` page:
  * I can see all the lists of users that I am following in chronological order (most recent on top).
* When I'm on the `/:user_id` page:
  * I can see all the lists of a single user that I am following in chronological order (most recent on top).
* As a logged in user, I want to see the lists of any public users. 
* When I'm on the `/explore` page:
  * I can see all the lists of public users that I am not following in chronological order (most recent on top).

### Updating Lists

* As a logged in user, I want to update any list of my own.
* When I'm on any list page of my own:
  * I can toggle completion of list items.
  * I can click a button to edit the list.
* When I'm on the `/lists/:list_id/edit` page:
  * I can change the title and caption for my list.
  * I can upload a new image to set as the background image of my list.
  * I can add/remove/change/reorder items in my list.
  * I can change the style of the title and list items inside of text editors.

### Deleting Lists

* As a logged in user, I want to delete any list of my own.
* When I'm on any list page of my own:
  * I can click a button to delete the list.

## Comments

### Creating Comments

* As a logged in user, I want to add comments to any list of my own, of any user I follow, or of any public user.
* When I'm on the `/` or `/explore` page:
  * I can add comments to any of the lists of users that I am following.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can add comments to any of the lists.

### Viewing Comments

* As a logged in user, I want to see all the comments of any list of my own, of any user I follow, or of any public user.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can see all comments of any of the lists.

### Updating Comments

* As a logged in user, I want to update any comment of my own.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can edit comments on a clearly laid out form in-place of the original comment.

### Deleting Comments

* As a logged in user, I want to delete any comment of my own or any comments from any list of my own.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can delete comments with an easy to find button.

## Likes

### Creating Likes

* As a logged in user, I want to like any list of my own, of any user that I follow, or of any public user.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can like the list with an easy to find button.

### Viewing Likes

* As a logged in user, I want to like any list of my own or of any user that I follow, or of any public user.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can see the total amount of likes for that list.

### Deleting Likes

* As a logged in user, I want to unlike any list of my own or of any user that I follow, or of any public user.
* When I'm on any list page of my own, of any user I follow, or of any public user.
  * I can unlike the list with an easy to find button.

## Follows

### Creating Follows

* As a logged in user, I want to follow other users.
* When I'm on the `/:user_id` page:
  * I can follow the user with an easy to find button.

### Viewing Follows

* As a logged in user, I want to know how many followers and following a user has.
* When I'm on the `/:user_id` page:
  * I can see the total amount of following.
  * I can see the total amount of followers.

### Deleting Follows

* As a logged in user, I want to unfollow other users.
* When I'm on the `/:user_id` page:
  * I can unfollow the user with an easy to find button.
* As a logged in user, I want to remove any of my followers.
* When I'm on the `/:user_id` page:
  * I can remove the follower with an easy to find button.

## Search

### Searching Lists

* As a logged in user, I want to search for any public lists or any list of my own.
* When I'm on any page:
  * I can search for lists via title or caption.

### Searching Users

* As a logged in user, I want to search for users.
* When I'm on any page:
  * I can search for users via username or name.
