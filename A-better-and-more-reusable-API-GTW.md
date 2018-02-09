This wiki page summarizes the thoughts and discussions behind 5GTANGO's issue [#225](https://git.cs.upb.de/5gtango/UserStories/issues/225) (pictures' source available [here](https://git.cs.upb.de/5gtango/generalInfo/wikis/plantuml-graphics-for-a-better-and-more-reusable-api-gtw)).

**This is a WiP**!

# Context
In SONATA's v3, the Gatekeeper has the architecture shown below.

![The Gatekeeper's high level architecture.](images/SONATA-GK-HighLevelArchitecture.png)

This architecture has served us very well, but we can improve it in order to make the [`Security Gateway`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-sec-gw) and the [`Gatekeeper API`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkapi) more re-usable (namely for the [5GTANGO](http://5gtango.eu/) project, where there'll be a Validation&Verification Platform with similar needs in terms of an **API Gateway**).

# Discussion
The [`Security Gateway`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-sec-gw) and the [`Gatekeeper API`](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkapi) modules shown above can be made generic so that they can also serve the V&V Platform.

The result would be something like it is shown in the next picture.

![Proposed API Gateway, to serve both V&V and Service Platforms.](images/to_be_api_gateway.png)

Eventually, more modules could also be made autonomous in order to be re-used (e.g., the `Package Manager`).

This `API Gateway` could be re-used as shown in the next picture:

![How the API Gateway could be re-used](images/to_be_shared_gateway.png)

This clearer separation would allow for a (later) replacement of this `API GTW` by another one, like **AWS**'s, **Kong**'s, etc. This is not done at the moment since we would have to pay for AWS sooner or later and using Kong would mean to migrate User Management, KPIs, etc, to their plugins.

# Conclusion


