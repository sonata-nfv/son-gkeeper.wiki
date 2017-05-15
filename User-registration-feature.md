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
```shel
$ curl -d '{"username":"sonata","password":"1234","user_type":"developer","email":"sonata@sonata-nfv.eu"}' <IP>:<port>/api/v2/users
```

# See also
* ...