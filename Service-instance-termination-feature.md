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

# Results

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