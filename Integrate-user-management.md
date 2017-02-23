This pages summarises the design of the **User Management** module into the **Gatekeeper**

# Proposed Gatekeeper API
[D4.2](http://sonata-nfv.eu/content/d42-service-platform-first-operational-release-and-documentation) lists candidate API for this module, which is:

* `/roles`: 
* `/users`: 

This API still misses details, such as:
* will we be able to `search` by `user name`?
* what will be needed to incorporate micro-service registration?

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