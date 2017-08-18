Running service instances may be stoped (terminated) at any time, by the customer who has asked for its instantiation in the first place.

# Input data
Termination a service instance requires a `POST` with the following headers:

|Name|Value|Mandatory?|Description|
|-|-|-|-|
|`Authorization`|`Bearer <user_token>`|Yes|A valid user token, obtained after a successful login.|

The body of the `POST` should contain the following fields:

|Field|Mandatory?|Description|
|-|-|-|
|`service_instance_uuid`|Yes|The `UUID` of the service instance.|
|`request_type`|Yes|This field should contain the value (a `string`) 'TERMINATE'.|

Using a tool such as `curl`, the following request can be made:

```
$ curl -X POST \
> -H "Authorization:Bearer <valid user token> \
> -d '{"service_instance_uuid":<service instance uuid>, "request_type":"TERMINATE"}' \
> https://<service platform url>/api/v2/requests
```

# Results
HTTP/1.1 200 OK
Content-Length: 628
Content-Type: application/json
Link: <http://sp.int3.sonata-nfv.eu:32001/api/v2/requests?offset=0&limit=10>; rel="first",<http://sp.int3.sonata-nfv.eu:32001/api/v2/requests?offset=0&limit=10>; rel="last"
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