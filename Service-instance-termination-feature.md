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


# Examples
## Terminating a service instance
Preconditions:
* there is a [[registered user|User registration feature]] with a [[valid token|User login feature]];
* there is a [[service instance|Service instantiation feature]] running;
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