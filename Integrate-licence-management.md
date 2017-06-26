This pages summarises the design of the **Licence Management** module into the **Gatekeeper**. The module is read for some time now, but the API is not yet calling it/reacting to the results returned by it.

This supports issue [#733](https://github.com/sonata-nfv/son-gkeeper/issues/733).

# What is a licence?
A licence is an authorization for a:

* **Customer** to instantiate a service;
* **Developer** to reuse a package (with a service and functions within).

# Where can I find a licence?
Licences can be bought in a **Licence Store**. 

In order to keep things simple, we provide a Licence Store where both **Customers** and **Developers** can buy licences (see the **BSS** module).