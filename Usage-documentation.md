This page has the usage documentation of the Gatekeeper module of the SONATA Platform.

# Introduction
The **Gatekeeper** is the entry module of the **SONATA Service platform**, as shown below (from [here][1]). 

![The Gatekeeper in the SONATA architecture.](images/Implementation_architecture_post_athens_4x3.png)

As it is represented, every external interaction goes through the **Gatekeeper**, the most relevant one being the **SONATA's Software Development Kit** (SDK).

# Architecture
 (Module internals and data model)

The **Gatekeeper**'s internal architecture is shown next.

![The Gatekeeper's high level architecture.](images/SONATA-GK-HighLevelArchitecture.png)

We have adopted a **micro-service** based architecture, with each micro-service in it's own container ([docker][2] containers), orchestrated with [this](https://github.com/sonata-nfv/son-gkeeper/blob/master/docker-compose.yml) file.

# Usage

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
## Instructions and specs for deployment
## Instructions and specs for configuration

[1]: http://sonata-nfv.eu/sites/default/files/sonata/public/content-files/deliverables/SONATA%20D4.1%20Orchestrator%20Prototype.pdf
[2]: http://www.docker.com