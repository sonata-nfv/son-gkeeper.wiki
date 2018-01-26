This wiki page summarizes the thoughts and discussions behind 5GTANGO's issue [#225](https://git.cs.upb.de/5gtango/UserStories/issues/225).

**This is a WiP**!

# Context
In SONATA's v3, the Gatekeeper has the architecture shown below.

![The Gatekeeper's high level architecture.](images/SONATA-GK-HighLevelArchitecture.png)

The [`Security Gateway`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-sec-gw) and the [`Gatekeeper API`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkapi) modules shown can be made generic so that they can also serve the V&V Platform.

# Discussion
![Proposed API Gateway, to serve both V&V and Service Platforms.](images/5GTANGO-ToBeAPI-Gateway.png)
# Conclusion


