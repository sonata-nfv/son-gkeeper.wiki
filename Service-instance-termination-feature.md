Running service instances may be stoped (terminated) at any time, by the customer who has asked for its instantiation in the first place.

# Input data
Termination a service instance requires a `POST` with the following headers:

Name|Value|Mandatory?|Comments
-|-|-|-
`Authorization`|`Bearer <user_token>`|Yes|A valid user token, obtained after a successful login.

The body of the `POST` should contain the following fields:

Field|Mandatory?|Comments
-|-|-
`service_instance_uuid`|Yes|The `UUID` of the service instance.
`request_type`|Yes|This field should contain the value (a `string`) 'TERMINATE'.

Using a tool such as `curl`, the following request can be made:

```
$ curl -X POST \
> -H "Authorization:Bearer <valid user token> \
> -d '{"service_instance_uuid":<service instance uuid>, "request_type":"TERMINATE"}' \
> https://<service platform url>/api/v2/requests
```

# Results
Results of the above call can be one of the following:

HTTP code|Headers|Data|Comments
:-:|-|-|-
201|<ul><li>`Content-Type: application/json`</li><li>`Content-Length: 313`</li></ul>|Created entity (see Examples section, below)|Note the `"status":"NEW"` field.
400|<ul><li>`Content-Type: application/json`</li><li>`Content-Length: 57`</li></ul>|`{"error": {"code": 400, "message": "No request was created"}}`|Whenever an access is tried with a missing or invalid parameter.
401|<ul><li>`Content-Type: application/json`</li><li>`Content-Length: 77`</li></ul>|<ul><li>`{"error": {"code": 401, "message": "Unauthorized: missing authorization header"}}`</li><li>`{ "error": { "code": 401, "message": "Unauthorized: token eyJhbGciO...jlDQ is not active"}}`</li></ul>|Whenever an access is tried with a missing or out-of-date user token.

HTTP/1.1 200 OK
Content-Length: 628
Content-Type: application/json
Link: <http://<service platform url>/api/v2/requests?offset=0&limit=10>; rel="first",<http://<service platform url>/api/v2/requests?offset=0&limit=10>; rel="last"
Record-Count: 2
X-Content-Type-Options: nosniff

$ http sp.int3.sonata-nfv.eu:32001/api/v2/requests service_instance_uuid=$SIUUID request_type='TERMINATE' authorization:"bearer $ACCESS_TOKEN"
HTTP/1.1 201 Created
Content-Length: 313
Content-Type: application/json
X-Content-Type-Options: nosniff

{
    "created_at": "2017-08-18T12:24:20.938Z", 
    "egress": null, 
    "id": "b487d5ef-6104-40af-9963-614f4fb49080", 
    "ingress": null, 
    "request_type": "TERMINATE", 
    "service_instance_uuid": "e4129125-09bb-450f-9224-01d7e7bc41d0", 
    "service_uuid": "69ec1135-e556-4223-bd3b-ce8d7a289656", 
    "status": "NEW", 
    "updated_at": "2017-08-18T12:24:20.938Z"
}

[
    {
        "created_at": "2017-08-18T12:21:59.421Z", 
        "egress": null, 
        "id": "43ba6e52-55c6-4669-aa4d-b57073378eed", 
        "ingress": null, 
        "request_type": "CREATE", 
        "service_instance_uuid": "e4129125-09bb-450f-9224-01d7e7bc41d0", 
        "service_uuid": "69ec1135-e556-4223-bd3b-ce8d7a289656", 
        "status": "READY", 
        "updated_at": "2017-08-18T12:23:00.554Z"
    }, 
    {
        "created_at": "2017-08-18T12:24:20.938Z", 
        "egress": null, 
        "id": "b487d5ef-6104-40af-9963-614f4fb49080", 
        "ingress": null, 
        "request_type": "TERMINATE", 
        "service_instance_uuid": "e4129125-09bb-450f-9224-01d7e7bc41d0", 
        "service_uuid": "69ec1135-e556-4223-bd3b-ce8d7a289656", 
        "status": "NEW", 
        "updated_at": "2017-08-18T12:24:20.938Z"
    }
]

HTTP/1.1 401 Unauthorized
Connection: keep-alive
Content-Length: 1847
Content-Type: application/json
Date: Fri, 18 Aug 2017 13:12:11 GMT
Server: nginx/1.11.10
X-Content-Type-Options: nosniff

{
    "error": {
        "code": 401, 
        "message": "Unauthorized: token eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJPdFQ3WEkzRXYxRWp6eW9MbWZSTVZfMVpYaDZuWDVRV3JrVUJ5eVBvLXowIn0.eyJqdGkiOiI5NThjNDcwMS03NzNhLTQyMWUtYTNhZi1lYTM3ZTE4MDA1Y2YiLCJleHAiOjE1MDMwNjAwNzAsIm5iZiI6MCwiaWF0IjoxNTAzMDU4ODcwLCJpc3MiOiJodHRwOi8vc29uLWtleWNsb2FrOjU2MDEvYXV0aC9yZWFsbXMvc29uYXRhIiwiYXVkIjoiYWRhcHRlciIsInN1YiI6IjQwYjA3MzQ2LTgzNDYtNGY2My1hNzE3LTRjM2QxODZmMGMwYSIsInR5cCI6IkJlYXJlciIsImF6cCI6ImFkYXB0ZXIiLCJhdXRoX3RpbWUiOjAsInNlc3Npb25fc3RhdGUiOiI1ZWQ1OGMxYi1jN2JjLTRhMzItYTUzOC0xOWI5YWY3NGRjZjUiLCJhY3IiOiIxIiwiYWxsb3dlZC1vcmlnaW5zIjpbImh0dHA6Ly9zb24tZ3RrdXNyOjU2MDAiXSwicmVhbG1fYWNjZXNzIjp7InJvbGVzIjpbImFkbWluIiwidW1hX2F1dGhvcml6YXRpb24iXX0sInJlc291cmNlX2FjY2VzcyI6eyJyZWFsbS1tYW5hZ2VtZW50Ijp7InJvbGVzIjpbInZpZXctcmVhbG0iLCJ2aWV3LWlkZW50aXR5LXByb3ZpZGVycyIsIm1hbmFnZS1pZGVudGl0eS1wcm92aWRlcnMiLCJpbXBlcnNvbmF0aW9uIiwicmVhbG0tYWRtaW4iLCJjcmVhdGUtY2xpZW50IiwibWFuYWdlLXVzZXJzIiwicXVlcnktcmVhbG1zIiwidmlldy1hdXRob3JpemF0aW9uIiwicXVlcnktY2xpZW50cyIsInF1ZXJ5LXVzZXJzIiwibWFuYWdlLWV2ZW50cyIsIm1hbmFnZS1yZWFsbSIsInZpZXctZXZlbnRzIiwidmlldy11c2VycyIsInZpZXctY2xpZW50cyIsIm1hbmFnZS1hdXRob3JpemF0aW9uIiwibWFuYWdlLWNsaWVudHMiLCJxdWVyeS1ncm91cHMiXX0sImFjY291bnQiOnsicm9sZXMiOlsibWFuYWdlLWFjY291bnQiLCJtYW5hZ2UtYWNjb3VudC1saW5rcyIsInZpZXctcHJvZmlsZSJdfX0sIm5hbWUiOiJBZG1pbiBEZWZhdWx0IiwicHJlZmVycmVkX3VzZXJuYW1lIjoic29uYXRhIiwiZ2l2ZW5fbmFtZSI6IkFkbWluIiwiZmFtaWx5X25hbWUiOiJEZWZhdWx0IiwiZW1haWwiOiJzb25hdGEuYWRtaW5AZW1haWwuY29tIn0.Zz_meIGtqUPtZ0ulnDw6GbaWkZE7DAJ25k-aTM_tCCxJ9DUJY4OgNX31u4gihcVMjo80dEQAnebT4ya7vgJoHzsnY031MqceMQmuiuoX_07MfbhQkiuxLE1r61KMSah2h8sBiYVQXu__x2fBTTm1JUQ_DXCYR1KqtwVpFcLovU77_3lGZ1UkJjFfoXZQi8xGppM7wnV6m7d-ujzygh4kHZVujgVpGSBnqYpX43VPyvya7t-ofUZAOXyw6w_04tPwjAnIxNzHHcXkpXx-SAGu3vNyhoPInuYSEYfFBOBRfy1NetdG7ke8-FudSautTQekQd4mRJkcA7FRyngsqYjlDQ is not active"
    }
}

# Examples
`http sp.int3.sonata-nfv.eu:32001/api/v2/sessions username=sonata password=1234`
`export A=...`
`http sp.int3.sonata-nfv.eu:32001/api/v2/services authorization:"bearer $A"`
`export SUUID=...`
`http sp.int3.sonata-nfv.eu:32001/api/v2/requests service_uuid=$SUUID ingresses=[] egresses=[] authorization:"bearer $A"`

`# Repeat until service instance uuid is available`
`http sp.int3.sonata-nfv.eu:32001/api/v2/requests authorization:"bearer $A"`
`http sp.int3.sonata-nfv.eu:32001/api/v2/requests service_instance_uuid=$SIUUID request_type='TERMINATE' authorization:"bearer $A"`

`# list users`
`http sp.int3.sonata-nfv.eu:32001/api/v2/users authorization:"bearer $A"`
<service_platform_url>

# See also
* BSS
* GUI
* [[User login|User login feature]]
* [[User registration|User registration feature]]