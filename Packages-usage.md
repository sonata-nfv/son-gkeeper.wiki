This page details the **Package**-related endpoints of the SONATA Gatekeeper API.

# `/packages`
## POST
* Request:
```
curl -X POST <base URL>/packages \
  -F "package=@<package file name> "
```

$ curl -vi -X POST -F "package=@../son-schema/package-descriptor/examples/sonata-demo.son" http://sp.int.sonata-nfv.eu:32001/api/v2/packages

The `username` must not exist already in the system. The fields shown in the request are all mandatory. Extra fields are: `first_name`, `last_name`, `phone_number`, `certificate` and `public_key`.

* Response:
```
{
    "created_at": "2017-08-25T13:17:22+00:00", 
    "email": "myself@example.com", 
    "user_type": "developer", 
    "username": "myself", 
    "uuid": "cb2790f8-bdd5-4293-8a77-bc570714f535"
}
```

## GET

* Request:
```
curl -X GET <base URL>/users -H 'authorization:bearer <token>'
```

* Response:

When the authorization token used belongs to a user of type `admin`, a list of all users is presented
```
[
    {
        "created_at": "2017-08-25T13:16:12+00:00", 
        "email": "demo.user@email.com", 
        "first_name": "Demo", 
        "last_name": "User", 
        "user_type": "developer", 
        "username": "mydemo", 
        "uuid": "c4584602-090e-4f05-9022-4ebfa88508d8"
    }, 
    {
        "created_at": "2017-08-25T13:16:07+00:00", 
        "email": "sonata.admin@email.com", 
        "first_name": "Admin", 
        "last_name": "Default", 
        "user_type": "admin", 
        "username": "myadmin", 
        "uuid": "d60af432-25bd-47b9-83f2-4396e3b202f2"
    }, 
    {
        "created_at": "2017-08-25T13:17:22+00:00", 
        "email": "sonata-1503667042@sonata-nfv.eu", 
        "user_type": "developer", 
        "username": "myself", 
        "uuid": "771123c8-c860-4e97-8be1-0fe35e52a685"
    }
]
```

When the authorization token used belongs to a user that has been created with type either `developer` or `customer`, only that user's data is presented
```
{
    "created_at": "2017-08-25T13:17:22+00:00", 
    "email": "sonata-1503667042@sonata-nfv.eu", 
    "user_type": "developer", 
    "username": "myself", 
    "uuid": "771123c8-c860-4e97-8be1-0fe35e52a685"
}
```

## GET

# `/packages/<package_uuid>`
## GET
## DELETE

# `/packages/<package_uuid>/download`
## GET