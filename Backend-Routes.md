## Authentication

* An unregistered user can sign up for an account. After successful registration, a session is established.
  * `POST /api/auth/signup`
* A registered user can log in to their existing account, establishing a session.
  * `POST /api/auth/login`
* A logged in user can log out, ending the session.
  * `POST /api/auth/logout`

## Users

* A logged in user can update their own information.
  * `PUT /api/users/:user_id`
* A logged in user can view all users.
  * `GET /api/users/all`
* A logged in user can view all public users that they do not already follow.
  * `GET /api/users/public`
* A logged in user can view all users they follow.
  * `GET /api/users/followings`
* A logged in user can view all users that follow them.
  * `GET /api/users/followers`
* A logged in user can view a single user.
  * `GET /api/users/:user_id`

## Lists

* A logged in user can create a new list.
  * `POST /api/lists`
* A logged in user can create a new list item.
  * `POST /api/lists/:list_id/items`
* A logged in user can update their own list and list style.
  * `PUT /api/lists/:list_id`
* A logged in user can update their own list item.
  * `PUT /api/lists/items/:li_id`
* A logged in user can delete their own list.
  * `DELETE /api/lists/:list_id`
* A logged in user can delete their own list item.
  * `DELETE /api/lists/items/:li_id`
* A logged in user can view all lists of public users and their own lists.
  * `GET /api/lists/all`
* A logged in user can view all lists of public users that they do not already follow.
  * `GET /api/lists/public`
* A logged in user can view all lists of users they follow.
  * `GET /api/lists/followings`
* A logged in user can view a single list.
  * `GET /api/lists/:list_id`

## Comments

* A logged in user can create a new comment.
  * `POST /api/comments/:list_id`
* A logged in user can update their own comment.
  * `PUT /api/comments/:comment_id`
* A logged in user can delete their own comment or any comment on their own list.
  * `DELETE /api/comments/:comment_id`
* A logged in user can view a single list's comments.
  * `GET /api/comments/:list_id`

## Likes

* A logged in user can like a list.
  * `POST /api/likes/:list_id`
* A logged in user can unlike a list.
  * `DELETE /api/likes/:list_id`
* A logged in user can view all likes of a single list.
  * `GET /api/likes/:list_id`

## Follows

* A logged in user can follow another user.
  * `POST /api/follows/:user_id`
* A logged in user can unfollow another user.
  * `DELETE /api/follows/:user_id`
* A logged in user can remove a follower.
  * `DELETE /api/follows/remove/:user_id`

