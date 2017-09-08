This page has the usage documentation of the Gatekeeper module of the SONATA Platform.

The son-gkeeper REST API endpoints are coded in [these](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkapi/routes) files. The following pages give the details of the implemented REST API.

The base `URL` used throughout this documentation (`<base URL>` from here on) is in the form of `http://<service platform url>/api/v2`.

* [[Authentication|Authentication usage]]
* [[Packages|Packages usage]]
* [[Services|Services usage]]
* [[Functions|Functions usage]]
* [[Records|Records usage]]
* [[Requests|Requests usage]]
* [[VIMs/WIMs|VIMs and WIMs usage]]
* [[KPIs|KPIs usage]]
* [[Licences|Licences usage]]
* [[Administration|Administration usage]]

# Build and install
## Install
Installing the Gatekeeper is really easy. You'll need:

1. the [ruby](http://www.ruby-lang.org) programming language: we prefer doing this by using a version manager tool such as [rvm](https://rvm.io) or [rbenv](http://rbenv.org) (we are using version **2.2.3**);
1. in each one of the subfolders, just run:
  1. `bundle install`
  1. please follow each specific folder's instructions on which environment variables to set
  1. `foreman start`

## Configuration
