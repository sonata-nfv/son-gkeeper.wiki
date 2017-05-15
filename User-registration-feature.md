In order for the Service Platform to be able to control who can access which resources, we need to **know who the user is**. 

# Kinds of users
In the Sonata Service Platform, users may be of three types:
* **Admins:** as expected, these are a special kind of users. The default admin user is defined at the Service Platform's set-up and instalation
* **Developers:**
* **Customers:** 
 
# Examples
This section shows some examples of usage of this **user registration** feature.

## Registering a user using the GUI
To register a new user using the GUI you must ...
<see `son-gui`>

## Registering a user using the API
To register a new user using the API you may use any tool, such as `curl`, like in
```shell
$ curl -d '{"username":"sonata","password":"1234","user_type":"developer","email":"sonata@sonata-nfv.eu"}' <IP>:<port>/api/v2/users
```
These fields are:
* `username`: must be unique within the platform;
* `password`: never, ever show these lines to anyone;
* `user_type`: it should be either 'developer` or `customer`;
* `email`: must be unique within the platform.

A successful **user registration** returns the `username` and the user `uuid`, like in
```shell
{"username":"sonata","uuid":"9f107932-19b0-4e9e-87e9-3b0b2ec318a7"}
```

# See also
* [[User login|User login feature]]
* [[Micro-service registration|Micro-service registration feature]]
* [[Micro-service login|Micro-service login feature]]

