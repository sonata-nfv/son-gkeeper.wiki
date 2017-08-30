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
[
    {
        "created_at": "2017-08-30T14:34:43.512+00:00", 
        "descriptor_reference": "9df6a98f-9e11-4cb7-b3c0-b1375e7ca1a1", 
        "descriptor_version": "nsr-schema-01", 
        "forwarding_graphs": [
            {
                "constituent_vnfs": [
                    "vnf_vtc_test", 
                    "vnf_vbar", 
                    "vnf_vfoo"
                ], 
                "fg_id": "fg01", 
                "network_forwarding_paths": [
                    {
                        "connection_points": [
                            {
                                "connection_point_ref": "input", 
                                "position": 1
                            }, 
                            {
                                "connection_point_ref": "vnf_vbar:input", 
                                "position": 2
                            }, 
                            {
                                "connection_point_ref": "vnf_vbar:output", 
                                "position": 3
                            }, 
                            {
                                "connection_point_ref": "vnf_vfoo:input", 
                                "position": 4
                            }, 
                            {
                                "connection_point_ref": "vnf_vfoo:output", 
                                "position": 5
                            }, 
                            {
                                "connection_point_ref": "output", 
                                "position": 6
                            }
                        ], 
                        "fp_id": "fg01:fp01", 
                        "policy": "none"
                    }
                ], 
                "number_of_endpoints": 2, 
                "number_of_virtual_links": 3
            }
        ], 
        "network_functions": [
            {
                "vnfr_id": "27155554-02d7-46a9-a7bb-4f4162b3ac19"
            }, 
            {
                "vnfr_id": "52f9e7e6-f2ca-4361-abcd-3c4e746e06b5"
            }
        ], 
        "status": "normal operation", 
        "updated_at": "2017-08-30T14:34:43.512+00:00", 
        "uuid": "95e9b668-5726-4998-8ed4-d8d7e7fd2225", 
        "version": "1", 
        "virtual_links": [
            {
                "connection_points_reference": [
                    "vnf_vbar:mgmt", 
                    "vnf_vfoo:mgmt", 
                    "mgmt"
                ], 
                "connectivity_type": "E-LAN", 
                "id": "mgmt"
            }, 
            {
                "connection_points_reference": [
                    "input", 
                    "vnf_vbar:input"
                ], 
                "connectivity_type": "E-Line", 
                "id": "input-2-fw"
            }, 
            {
                "connection_points_reference": [
                    "vnf_vbar:output", 
                    "vnf_vfoo:input"
                ], 
                "connectivity_type": "E-Line", 
                "id": "vbar-2-vfoo"
            }, 
            {
                "connection_points_reference": [
                    "vnf_vfoo:output", 
                    "output"
                ], 
                "connectivity_type": "E-Line", 
                "id": "vfoo-2-out"
            }
        ]
    }
]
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
curl <base URL>/records/services/95e9b668-5726-4998-8ed4-d8d7e7fd2225 \
  -H 'authorization:bearer <token>'
```
* Response:
```
{
    "created_at": "2017-08-30T14:34:43.512+00:00", 
    "descriptor_reference": "9df6a98f-9e11-4cb7-b3c0-b1375e7ca1a1", 
    "descriptor_version": "nsr-schema-01", 
    "forwarding_graphs": [
        {
            "constituent_vnfs": [
                "vnf_vtc_test", 
                "vnf_vbar", 
                "vnf_vfoo"
            ], 
            "fg_id": "fg01", 
            "network_forwarding_paths": [
                {
                    "connection_points": [
                        {
                            "connection_point_ref": "input", 
                            "position": 1
                        }, 
                        {
                            "connection_point_ref": "vnf_vbar:input", 
                            "position": 2
                        }, 
                        {
                            "connection_point_ref": "vnf_vbar:output", 
                            "position": 3
                        }, 
                        {
                            "connection_point_ref": "vnf_vfoo:input", 
                            "position": 4
                        }, 
                        {
                            "connection_point_ref": "vnf_vfoo:output", 
                            "position": 5
                        }, 
                        {
                            "connection_point_ref": "output", 
                            "position": 6
                        }
                    ], 
                    "fp_id": "fg01:fp01", 
                    "policy": "none"
                }
            ], 
            "number_of_endpoints": 2, 
            "number_of_virtual_links": 3
        }
    ], 
    "network_functions": [
        {
            "vnfr_id": "27155554-02d7-46a9-a7bb-4f4162b3ac19"
        }, 
        {
            "vnfr_id": "52f9e7e6-f2ca-4361-abcd-3c4e746e06b5"
        }
    ], 
    "status": "normal operation", 
    "updated_at": "2017-08-30T14:34:43.512+00:00", 
    "uuid": "95e9b668-5726-4998-8ed4-d8d7e7fd2225", 
    "version": "1", 
    "virtual_links": [
        {
            "connection_points_reference": [
                "vnf_vbar:mgmt", 
                "vnf_vfoo:mgmt", 
                "mgmt"
            ], 
            "connectivity_type": "E-LAN", 
            "id": "mgmt"
        }, 
        {
            "connection_points_reference": [
                "input", 
                "vnf_vbar:input"
            ], 
            "connectivity_type": "E-Line", 
            "id": "input-2-fw"
        }, 
        {
            "connection_points_reference": [
                "vnf_vbar:output", 
                "vnf_vfoo:input"
            ], 
            "connectivity_type": "E-Line", 
            "id": "vbar-2-vfoo"
        }, 
        {
            "connection_points_reference": [
                "vnf_vfoo:output", 
                "output"
            ], 
            "connectivity_type": "E-Line", 
            "id": "vfoo-2-out"
        }
    ]
}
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