In order for the Service Platform to be able to control who can access which resources, we need to **know who the user is**. 

# Kinds of users
In the Sonata Service Platform, users may be of three types:
* **Admins:** those with a little more privileges than others. The default admin user is defined at the Service Platform's set-up and installation (see `son-install`);
* **Developers:** those developing services and functions, and uploading them in the form of packages;
* **Customers:** those buying services (or, instantiations of services).

Non-admin users of the Service Platform are able to register users either through the GUI (see `son-gui`, for developers), the BSS (see `son-bss`, for customers), or directly through the API.
 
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
* `username`: the user's name, must be unique within the platform;
* `password`: the user's password, remember to never, ever show these lines to anyone;
* `user_type`: the user's type, should be either 'developer` or `customer`;
* `email`: the user's email, must be unique within the platform.

A successful **user registration** returns the `username` and the user `uuid`, like in
```shell
{"username":"sonata","uuid":"9f107932-19b0-4e9e-87e9-3b0b2ec318a7"}
```

## User Management admins

Default admin account (master):

By default there is no admin user created so you won't be able to login to the User Management nor the admin console. To create an admin account you need to use environment variables to pass in an initial username and password. This is done by setting in `son-gkeeper / son-keycloak / create_predefined_entities.sh`:
* `KEYCLOAK_USER=<USERNAME>`
* `KEYCLOAK_PASSWORD=<PASSWORD>`


Platform admin account:
* work in progress...

# See also
* [[User login|User login feature]]
* [[Micro-service registration|Micro-service registration feature]]
* [[Micro-service login|Micro-service login feature]]

