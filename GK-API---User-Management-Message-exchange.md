# Updated User Management API (Initial release version)

Action | HTTP method | Path | Response | Requires token
------ | ----------- | ---- | -------- | --------------
User Registration | POST | /api/v1/register/user | 201 Created<br>400: Bad request | No
Service Registration | POST | /api/v1/register/service | 201 Created<br>400: Bad request | No

User Management expected message format:

Examples:


Action | HTTP method | Path | Response | Requires token
------ | ----------- | ---- | -------- | --------------
User Log-in | POST | /api/v1/login/user | 200: OK<br>401: Unauthorized | No
Service Log-in | POST | /api/v1/login/service | 200: OK<br>401: Unauthorized | No

User Management expected message format:

Examples:


Action | HTTP method | Path | Response | Requires token
------ | ----------- | ---- | -------- | --------------			  
Log-out | POST | /api/v1/logout | 204: No Content<br>401: Unauthorized | Yes

User Management expected message format:

Examples:


Action | HTTP method | Path | Response | Requires token
------ | ----------- | ---- | -------- | --------------
Token Authorization | POST | /api/v1/authorize | 200: OK<br>401: Unauthorized  | Yes

User Management expected message format:

Examples:


# Authorization Endpoint:
* `/api/v1/authorize/?`: 
POST 
Expected query from Gatekeeper API, e.g. `/api/v1/authorize?path=/services/&method=GET`