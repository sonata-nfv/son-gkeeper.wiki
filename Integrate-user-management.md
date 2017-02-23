This pages summarises the design of the **User Management** module into the **Gatekeeper**

# Proposed Gatekeeper API
[D4.2](http://sonata-nfv.eu/content/d42-service-platform-first-operational-release-and-documentation) lists candidate API for this module, which is:

* `/roles`: 
* `/users`: 

This API still misses details, such as:
* will we be able to `search` by `user name`?
* what will be needed to incorporate micro-service registration?

The complete API (still a WiP) might be:
* `POST /users`: creates a user, with body of the request holding the needed data;
* `GET /users`: lists all users:
  * `GET /users?limit=10&offset=0`: lists all users with pagination (default values for `limit`and `offset` shown);
* `GET /users/:user_name`: lists data on a specific user (**Note:** `user_name` is used, not `user_uuid`);
* `PUT /users/:user_name`: updates data on a specific user (**Note:** `user_name` is used, not `user_uuid`);
* `DELETE /users/:user_name`: deletes data on a specific user (**Note:** `user_name` is used, not `user_uuid`);
  * it's ok if we do not delete the user record but just mark it as '`DELETED`', disallowing him/her from logging in;
* `POST /users/:user_name/session`: creates a session for that specific user (**Note:** `user_name` is used, not `user_uuid`);
* `DELETE /users/:user_name/session`: deletes the existing session for that specific user (**Note:** `user_name` is used, not `user_uuid`, and only one session per user is assumed);


# Existing User Management API

Action HTTP
method
Path Response Requires token
Registration POST /sessions/register
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
none
Log-in POST /sessions/login
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
none
Log-out POST /sessions/logout
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
bearer token
Token Authentication
POST /sessions/auth
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
bearer token
Token Authorization
POST /sessions/authorize
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
bearer token
Userinfo
(OAuth 2.0
Claims)
POST /users/<username>/userinfo
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
bearer token
User profile update
POST /users/<username>/profile
❼ 200 OK
❼ 40X
Unauthorized/Forbidden
bearer token
User authorization
management
POST /users/<username>/authorizations
❼ 200 OK
❼ 40X
Unauthorized/Forbidden