# Updated User Management API (Initial release version)

Action | HTTP method | Path | Response | Requires token | Notes
------ | ----------- | ---- | -------- | -------------- | -----
User Registration | POST | /api/v1/register/user | 201 Created<br>400: Bad request | none
Service Registration | POST | /api/v1/register/service | 201 Created<br>400: Bad request | none

Action | HTTP method | Path | Response | Requires token | Notes
------ | ----------- | ---- | -------- | -------------- | -----
User Log-in | POST | /api/v1/login/user | 200: OK<br>401: Unauthorized | none
Service Log-in | POST | /api/v1/login/service | 200: OK<br>401: Unauthorized | none

Action | HTTP method | Path | Response | Requires token | Notes
------ | ----------- | ---- | -------- | -------------- | -----				  
Log-out | POST | /api/v1/logout | 204: No Content<br>401: Unauthorized | bearer access_token

Action | HTTP method | Path | Response | Requires token | Notes
------ | ----------- | ---- | -------- | -------------- | -----
Token Authorization | POST | /api/v1/authorize | 200: OK<br>401: Unauthorized | bearer access_token

# Authorization Endpoint:
* `/api/v1/authorize/?`: 
POST 
Expected query from Gatekeeper API, e.g. `/api/v1/authorize?path=/services/&method=GET`