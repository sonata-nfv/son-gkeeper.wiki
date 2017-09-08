This wiki page details how the Gatekeeper integrates the [rate limiter](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkrlt) micro-service.

# Types of operations
The Gatekeeper API supports two kinds of operations:
* **anonymous operations:** the user of the API doesn't need to be logged in to use the operation;
* **user token validated operations:** the user of the API must provide a valid token to use the operation;

To keep things simple, we are using the [rate limiter](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkrlt) micro-service to control these two kinds of operations, but the module supports any number of limits.

# Defined limits
The above types of operations are defined in the [services.yml](https://github.com/sonata-nfv/son-gkeeper/blob/master/son-gtkapi/config/services.yml#L72) file of the Gatekeeper API as follows:
```yaml
      limits:
        anonymous_operations:
          description: Limit imposed to the user creation process (ten times per minute)
          period: 60 #in seconds
          limit: 10
        other_operations:
          description: Limit imposed to the remaining operations (once per second)
          period: 10 #in seconds
          limit: 10
```
When the Gatekeeper API is started, a [global default user `UUID` is generated](https://github.com/sonata-nfv/son-gkeeper/blob/master/son-gtkapi/gtk_api.rb#L94), which is used for the `anonymous_operations`. `other_operations` use the `user_name` found through the `token` that is passed by the user when requesting those operations to be performed.