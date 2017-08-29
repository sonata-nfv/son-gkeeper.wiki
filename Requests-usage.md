This page details the **Requests**-related endpoints of the SONATA Gatekeeper API.

Requests are made to create, update or delete service instances.

# `/requests`
## POST
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of requests.

* Request:
```
curl <base URL>/requests -H 'authorization:bearer <token>'
```
* Response:
```
{
    "created_at": "2017-08-29T11:04:48.100Z", 
    "egress": null, 
    "id": "0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82", 
    "ingress": null, 
    "request_type": "CREATE", 
    "service_instance_uuid": null, 
    "service_uuid": "e6d0fbd6-74be-43c6-959d-667f3ace1cb4", 
    "status": "NEW", 
    "updated_at": "2017-08-29T11:04:48.100Z"
}
```
## GET
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of requests.

* Request:
```
curl <base URL>/requests -H 'authorization:bearer <token>'
```
* Response:
```
[
    {
        "created_at": "2017-08-29T09:09:47.408Z", 
        "egress": null, 
        "id": "163ad959-8cee-450e-9780-34691ef76151", 
        "ingress": null, 
        "request_type": "CREATE", 
        "service_instance_uuid": null, 
        "service_uuid": "bd4d6260-e2ed-45c1-b117-a1ff0d43eadc", 
        "status": "ERROR", 
        "updated_at": "2017-08-29T09:12:10.444Z"
    }, 
    {
        "created_at": "2017-08-29T09:38:15.485Z", 
        "egress": null, 
        "id": "7282a2a4-24fd-4d20-a378-5c00a3d6305e", 
        "ingress": null, 
        "request_type": "CREATE", 
        "service_instance_uuid": null, 
        "service_uuid": "88e6be04-46d2-4245-85d3-3be692ce8a4f", 
        "status": "ERROR", 
        "updated_at": "2017-08-29T09:40:39.271Z"
    }, 
    {
        "created_at": "2017-08-29T11:04:48.100Z", 
        "egress": null, 
        "id": "0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82", 
        "ingress": null, 
        "request_type": "CREATE", 
        "service_instance_uuid": null, 
        "service_uuid": "e6d0fbd6-74be-43c6-959d-667f3ace1cb4", 
        "status": "ERROR", 
        "updated_at": "2017-08-29T11:04:56.142Z"
    }
]
```
