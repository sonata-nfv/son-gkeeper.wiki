This page details the **Records**-related endpoints of the SONATA Gatekeeper API.

Records are created or updated as a consequence of [[service instantiation|Requests usage]], which creates or updates one record per each service and function instance.

# `/records/services`
## GET
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of service records.

* Request:
```
curl <base URL>/records/services -H 'authorization:bearer <token>'
```
* Response:
```
```
# `/records/functions`
## GET
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of function records.

* Request:
```
curl <base URL>/records/functions -H 'authorization:bearer <token>'
```
* Response: