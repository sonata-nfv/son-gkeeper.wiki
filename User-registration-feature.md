In order for the Service Platform to be able to control who can access which resources, we need to **know who the user is**. 

**Also known as:** User sign-up.

# Kinds of users
In the Sonata Service Platform, users may be of three types:
* **Admins:** those with a little more privileges than others. The default admin user is defined at the Service Platform's set-up and installation (see `son-install`);
* **Developers:** those developing services and functions, and uploading them in the form of packages;
* **Customers:** those buying services (or, instantiations of services).

Non-admin users of the Service Platform are able to register users either through the GUI (see `son-gui`, for developers), the BSS (see `son-bss`, for customers), or directly through the API.

# User data

These fields are:
* `certificate`: the user's certificate (optional);
* `email`: the user's email, must be unique within the platform;
* `first_name`: the user's first name (optional at the Gatekeeper's API level, mandatory for Customers -- register in the BSS);
* `last_name`: the user's last name (optional at the Gatekeeper's API level, mandatory for Customers -- register in the BSS);
* `password`: the user's password, remember to never, ever show these lines to anyone;
* `private_key`: the user's private key (optional, but strongly recommended for developers);
* `user_type`: the user's type, should be either 'developer` or `customer`;
* `username`: the user's name, must be unique within the platform;

# Examples
This section shows some examples of usage of this **user registration** feature.

## Registering a user using the GUI
To register a new user using the GUI please check [here](https://github.com/sonata-nfv/son-gui/wiki).

## Registering a user using the API
To register a new user using the API you may use any tool, such as `curl`, like in
```shell
$ curl -d '{"username":"sonata","password":"1234","user_type":"developer","email":"sonata@sonata-nfv.eu"}' <IP>:<port>/api/v2/users
```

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

