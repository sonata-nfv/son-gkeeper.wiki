Function instances monitoring data is available to the function's developer both in synchronous and asynchronous form
## Asynchronous monitoring data
## Synchronous monitoring data

## Private functions
add licence verification
# Examples
First, make sure:

1. you are [[logged in|User login feature]] as the function's developer or have a (developer's) licence for it -- note the `access_token` field of the response;
    * [[register yourself|User registration feature]] otherwise;
1. find the function you want to monitor -- note the `uuid` field of the response;
    * [[on-board a package|Package on-boarding feature]] containing it, if you don't find it;
1. find the instance of the function you want to monitor -- note the `uuid` field of the response;
    * [[find a service|Service descriptor downloading feature]] containing that function;
    * [[instantiate that service|Service instantiation feature]];

## Asynchronous monitoring data
`…/functions/:function_uuid/instances/:instance_uuid/asynch-mon-data?metrics=cpu_util&since=…&until=…`

## Synchronous monitoring data
`…/functions/:function_uuid/instances/:instance_uuid/synch-mon-data?metrics=cpu_util&for=<number of seconds>`

# See also