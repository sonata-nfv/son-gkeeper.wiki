This page details the **VIMs**- and **WIMs**-related endpoints of the SONATA Gatekeeper API.

# `/vims`
## POST
Through this endpoint POST request, the Gatekeeper creates a VIM and submits it to the Infrastructure Abstraction module, returning a `JSON` formatted object that has just been created.


* Request:
```
curl <base URL>/vims -H 'authorization:bearer <token>' \
  -d '{"service_uuid":<service uuid>, "ingresses":[], "egresses":[]}'
          # {"compute_configuration":{"tenant_id":"name","vim_address":"ip_address",
          #                           "tenant_ext_router":"uuid","tenant_ext_net":"uuid",
          #                           "username":"username","pass":"password"},
          #  "networking_configuration":{"username":"username","pass":"password",
          #                              "vim_address":"ip_address"},
          #  "wim_id":"name",
          #  "country":"country",
          #  "city":"city"
          #  "name" : "nombre"}

```
If absent from the request, the `request_type` field is treated as having the value `CREATE`. The other possible value for this field is `TERMINATE`, for terminating a service instance that is running.

* Response:
```
{
    "created_at": "2017-08-29T11:04:48.100Z", 
    "id": "0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82", 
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
        "created_at": "2017-08-29T09:38:15.485Z", 
        "id": "7282a2a4-24fd-4d20-a378-5c00a3d6305e", 
        "request_type": "CREATE", 
        "service_instance_uuid": null, 
        "service_uuid": "88e6be04-46d2-4245-85d3-3be692ce8a4f", 
        "status": "ERROR", 
        "updated_at": "2017-08-29T09:40:39.271Z"
    }, 
    {
        "created_at": "2017-08-29T11:04:48.100Z", 
        "id": "0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82", 
        "request_type": "CREATE", 
        "service_instance_uuid": null, 
        "service_uuid": "e6d0fbd6-74be-43c6-959d-667f3ace1cb4", 
        "status": "INSTANTIATING", 
        "updated_at": "2017-08-29T11:04:56.142Z"
    }
]
```
# `/requests/<request id>`
## GET
Through this endpoint GET request, the Gatekeeper returns the `JSON` formatted request data.

* Request:
```
curl <base URL>/requests/0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82 \
  -H 'authorization:bearer <token>'
```
* Response:
``` 
{
    "created_at": "2017-08-29T11:04:48.100Z", 
    "id": "0da4fbc4-97bd-48ed-94ba-5ae4fd8fcb82", 
    "request_type": "CREATE", 
    "service_instance_uuid": null, 
    "service_uuid": "e6d0fbd6-74be-43c6-959d-667f3ace1cb4", 
    "status": "INSTANTIATING", 
    "updated_at": "2017-08-29T11:04:56.142Z"
}
```
