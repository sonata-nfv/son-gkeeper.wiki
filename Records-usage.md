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
# `/records/services/<service uuid>`
## PUT
Through this endpoint GET request, the Gatekeeper returns a `JSON` formatted paginated list of service records.

**Note:** this endpoint will soon become a [[request|Requests usage]], like the [[service instantiation or termination|Requests-usage#post]] requests.
 
* Request:
```
curl -X PUT <base URL>/records/services/<service uuid> -H 'authorization:bearer <token>' \
  -d '{"nsd_id":<service uuid>,"latest_nsd_id":<latest service descriptor uuid>}'
```
* Response:
```
```
## GET
Through this endpoint GET request, the Gatekeeper returns the `JSON` formatted service record.

* Request:
```
curl <base URL>/records/services/<service uuid> -H 'authorization:bearer <token>'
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
```
```
# `/records/functions/<function uuid>`
## GET
Through this endpoint GET request, the Gatekeeper returns the `JSON` formatted function record.

* Request:
```
curl <base URL>/records/functions -H 'authorization:bearer <token>'
```
* Response:
```
```