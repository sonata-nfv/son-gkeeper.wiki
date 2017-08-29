This page details the **VIMs**- and **WIMs**-related endpoints of the SONATA Gatekeeper API.

# `/vims`
## POST
Through this endpoint POST request, the Gatekeeper creates a VIM and submits it to the Infrastructure Abstraction module, returning a `JSON` formatted object that has just been created.


* Request:
```
curl <base URL>/vims -H 'authorization:bearer <token>' \
  -d '{"compute_configuration":{"tenant_id": "name", "vim_address": "ip_address", "tenant_ext_router": "uuid", "tenant_ext_net": "uuid", "username": "username", "pass": "password"}, "networking_configuration":
 {"username": "username", "pass": "password", "vim_address": "ip_address"}, "wim_id": "name", "country": "country", "city": "city", "name" : "nombre"}

```

* Response:
```
{
    
}
```
## GET
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of vims.

* Request:
```
curl <base URL>/vims -H 'authorization:bearer <token>'
```
* Response:
```
{
    "status":201,
    "count":1,
    "items":{
        "request_uuid":"f876549d-35a5-43fb-b9f4-a76e0199e84e"},
        "message":"OK"
}
```
# `/vims/<vim id>`
## GET
Through this endpoint GET request, the Gatekeeper returns the `JSON` formatted vim data.

* Request:
```
curl <base URL>/vims/f876549d-35a5-43fb-b9f4-a76e0199e84e \
  -H 'authorization:bearer <token>'
```
* Response:
``` 
[
    {
        "core_total":20,
        "core_used":12,
        "memory_total":51200,
        "memory_used":28672,
        "vim_city":"Athens",
        "vim_endpoint":"10.100.32.200",
        "vim_name":"Athens-200",
        "vim_uuid":"1111-22222222-33333333-4444"
    }
]
```
# `/wims/`
## POST
* Request:
* Response:
## GET
* Request:
```
```
* Response:
```
{
    "status":201,
    "count":1,
    "items":{
        "request_uuid":"25d94669-c581-44ec-86b2-65019100a440"
    },
    "message":"OK"
}
```
# `/wims/<wim id>`
* Request:
```
```
* Response:
```
[
    {
        "uuid":"1234-12345678-12345678-1234",
        "name":"AthensWan",
        "attached_vims": [
            "1111-22222222-33333333-4444"
        ]
    }
]
```