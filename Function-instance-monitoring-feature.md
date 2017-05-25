Function instances monitoring data is available to the function's developer both in synchronous and asynchronous form
## Asynchronous monitoring data
## Synchronous monitoring data

## Private functions
add licence verification
# Examples
First, make sure you're a [[registered user|User registration feature]], you are [[logged in|User login feature]] and you are the function's developer or have a (developer's) licence for it.

## Asynchronous monitoring data
`…/functions/:function_uuid/instances/:instance_uuid/asynch-mon-data?metrics=cpu_util&since=…&until=…`

## Synchronous monitoring data
`…/functions/:function_uuid/instances/:instance_uuid/synch-mon-data?metrics=cpu_util&for=<number of seconds>`

# See also