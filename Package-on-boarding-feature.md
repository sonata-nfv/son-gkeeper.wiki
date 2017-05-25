## Private packages
add licence verification

# Input data

# Results

# Examples
First, make sure you're a [[registered user|User registration feature]] and you are [[logged in|User login feature]].

`$ curl -vi -X POST -F "package=@../son-schema/package-descriptor/examples/sonata-demo.son" -H "Authorization:Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJ4TnoxQ2ozZXQ5cG8xTzh2aTNpSjc2eThtSF9iM1VFMmY4YWR2UGpRNDZrIn0.eyJqdGkiOiIzYzY2ODk1Ni1mZmExLTRlZTQtYmRhMi0wM2ZlMWMzMzMxOTIiLCJleHAiOjE0OTU0NTc1OTMsIm5iZiI6MCwiaWF0IjoxNDk1NDU3MjkzLCJpc3MiOiJodHRwOi8vc29uLWtleWNsb2FrOjU2MDEvYXV0aC9yZWFsbXMvc29uYXRhIiwiYXVkIjoiYWRhcHRlciIsInN1YiI6ImZlNTNhYzRmLTA1MmEtNGE0MS1iN2NkLTkxNGQ0YzY0YzJmOCIsInR5cCI6IkJlYXJlciIsImF6cCI6ImFkYXB0ZXIiLCJhdXRoX3RpbWUiOjAsInNlc3Npb25fc3RhdGUiOiI5NzM1ZTcxMi01YjhkLTQ5ZTYtYTEyMC0wNzFjNDg1MTk3YWIiLCJhY3IiOiIxIiwiY2xpZW50X3Nlc3Npb24iOiI3MDk4OGZkMS0zYTRjLTQ3ZjktOTE5MC01MDdkNmVlMjkyYTkiLCJhbGxvd2VkLW9yaWdpbnMiOlsiaHR0cDovL2xvY2FsaG9zdDo4MDgxIl0sInJlYWxtX2FjY2VzcyI6eyJyb2xlcyI6WyJkZXZlbG9wZXIiLCJ1bWFfYXV0aG9yaXphdGlvbiJdfSwicmVzb3VyY2VfYWNjZXNzIjp7ImFjY291bnQiOnsicm9sZXMiOlsibWFuYWdlLWFjY291bnQiLCJtYW5hZ2UtYWNjb3VudC1saW5rcyIsInZpZXctcHJvZmlsZSJdfX0sIm5hbWUiOiIiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJqYm9ubmV0IiwiZW1haWwiOiJqYm9ubmV0QGFsdGljZWxhYnMuY29tIn0.g2xSFFTNjZWFTwy1ZI29BgJ0MN3PA1d5ULedekzCvNiQCdim21uSesnVoUeDevcHu-BiWB0aIQjVyIdzYHqN3QzlWRa1OGCDOvi7QvbY1CGIAkKEyotmdj280nQixp0tHS3Of4AxMWFIc7VaBiySbOQmMAflQ7U4cLwL2P7BDMv24o5OfWdAERhzE-xRrw74wH5C1AjKZ4CkI8DR9cwsw69vLX9Gf3rGhwuT_Tk_6mmogJswgWjvbRnT41nhUItkZtaYrNQ6jBP7mXqtmOnB1lrJuIu0JG-87GNa0VkaZ5VcC_i1xiBxitj5S2pH-UmztGVkro8r-PHUIWE_PHDeFg"  <IP address>:<port>/api/v2/packages
`
Services
```
[
    {
        "created_at": "2017-05-25T12:35:54.807+00:00", 
        "md5": "712854511b531a16a9f466219554ad5f", 
        "nsd": {
            "author": "Felipe Vicens, Atos IT Solutions and Services Iberia", 
            "connection_points": [
                {
                    "id": "ns:mgmt", 
                    "interface": "ipv4", 
                    "type": "management"
                }, 
                {
                    "id": "ns:input", 
                    "interface": "ipv4", 
                    "type": "external"
                }, 
                {
                    "id": "ns:output", 
                    "interface": "ipv4", 
                    "type": "external"
                }
            ], 
            "description": "\"The network service descriptor for the SONATA,\n for qualification test 1VNF 1PoP\"\n", 
            "descriptor_version": "2.0", 
            "forwarding_graphs": [
                {
                    "constituent_vnfs": [
                        "vnf_vring"
                    ], 
                    "fg_id": "ns:fg01", 
                    "network_forwarding_paths": [
                        {
                            "connection_points": [
                                {
                                    "connection_point_ref": "ns:input", 
                                    "position": 1
                                }, 
                                {
                                    "connection_point_ref": "vnf_vring:input", 
                                    "position": 2
                                }, 
                                {
                                    "connection_point_ref": "vnf_vring:output", 
                                    "position": 3
                                }, 
                                {
                                    "connection_point_ref": "ns:output", 
                                    "position": 4
                                }
                            ], 
                            "fp_id": "ns:fg01:fp01", 
                            "policy": "none"
                        }
                    ], 
                    "number_of_endpoints": 2, 
                    "number_of_virtual_links": 2
                }
            ], 
            "name": "sonata-demo-1", 
            "network_functions": [
                {
                    "vnf_id": "vnf_vring", 
                    "vnf_name": "vring-vnf", 
                    "vnf_vendor": "eu.sonata-nfv", 
                    "vnf_version": "0.1"
                }
            ], 
            "vendor": "eu.sonata-nfv.service-descriptor", 
            "version": "0.1", 
            "virtual_links": [
                {
                    "connection_points_reference": [
                        "vnf_vring:mgmt", 
                        "ns:mgmt"
                    ], 
                    "connectivity_type": "E-LAN", 
                    "id": "mgmt"
                }, 
                {
                    "connection_points_reference": [
                        "ns:input", 
                        "vnf_ring:input"
                    ], 
                    "connectivity_type": "E-Line", 
                    "id": "input-2-vring"
                }, 
                {
                    "connection_points_reference": [
                        "vnf_vring:output", 
                        "ns:output"
                    ], 
                    "connectivity_type": "E-Line", 
                    "id": "vring-2-output"
                }
            ]
        }, 
        "signature": null, 
        "status": "active", 
        "updated_at": "2017-05-25T12:35:54.807+00:00", 
        "username": null, 
        "uuid": "617b0290-e59e-4570-a102-f7afcf312be5"
    }
]
```
# See also
* [[Micro-service login|Micro-service login feature]]
* [[Micro-service registration|Micro-service registration feature]]
* [[User login|User login feature]]
* [[User registration|User registration feature]]