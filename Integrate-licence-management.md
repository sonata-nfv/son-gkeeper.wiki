This pages summarises the design of the **Licence Management** module into the **Gatekeeper**. The module is read for some time now, but the API is not yet calling it/reacting to the results returned by it.

This supports issue [#733](https://github.com/sonata-nfv/son-gkeeper/issues/733).

**Note:** we are not yet considering **private packages**, but all the analysis below covers that scenario as well.

# What is a licence?
A licence is an authorization for a:

* **Customer** to instantiate a service;
* **Developer** to reuse a package (with a service and functions within).

That is, an **instantiation licence** is needed whenever a **Customer** wants to **instantiate a service** that is marked in its descriptor as `private`. A **reuse licence** is needed when a **Developer** wants to **reuse** a service or function that is marked in its descriptor as `private`.

If the package, service or function descriptor omits the type of the licence, it is assumed to be `public`.

# Where can I find (or buy) a licence?
Licences can be bought in a **Licence Store**. 

In order to keep things simple, we provide a Licence Store where both **Customers** and **Developers** can buy licences (see the **BSS** module).

# Licence for a package, a service or a function?
**Instantiation** licences only make sense for **services**, since customers do not have direct contact with the **package** or the **function** concepts.

**Reuse** licences make sense at all three levels:
1. at the **package** level, giving access to all the services and functions the package provides;
1. at the **service** level, allowing the service description to be reused;
1. at the **function** level, given the licence owner the right to reuse that specific function.

# Which processes create a licence?
Given the above, we have to create a licence in whenever we (successfully) **on-board** a package.

For the sake of simplicity, all these processes are:

1. assumed to be treated by the developer **off-line**, directly with the **Licence Store**;
1. simplified to just **service licensing**.

## Licensing a package

## Licensing a package's service

## Licensing a package's functions

# Which processes verify a licence?
Given the above, we have to verify the existence/validity of a licence in the following situations.

## Service instantiation
A `private` service can only be instantiated if the **customer** (the **BSS** user) requesting the instantiation has an **instantiation** licence to it.

`public` services can be instantiated without restrictions.

## Package download
A `private` package can only be downloaded if the **developer** (the **SDK** user) requesting the downloading has a **reuse** licence to it.

`public` packages can be downloaded without restrictions.

## Package metadata download
A `private` package metadata can only be downloaded if the **developer** (the **SDK** user) requesting the downloading has a **reuse** licence to it.

`public` packages' metadata can be downloaded without restrictions.
## Service metadata download
A `private` service metadata can only be downloaded if the **developer** (the **SDK** user) requesting the downloading has a **reuse** licence to it.

`Public` services' metadata can be downloaded without restrictions.
## Function metadata download
A `private` function metadata can only be downloaded if the **developer** (the **SDK** user) requesting the downloading has a **reuse** licence to it.

`public` functions' metadata can be downloaded without restrictions.
