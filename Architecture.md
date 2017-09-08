The **Gatekeeper**'s internal architecture is shown next.

![The Gatekeeper's high level architecture.](images/SONATA-GK-HighLevelArchitecture.png)

We have adopted a **micro-service** based architecture, with each micro-service in it's own container ([docker][2] containers), orchestrated with [this](https://github.com/sonata-nfv/son-gkeeper/blob/master/docker-compose.yml) file.

[2]: http://www.docker.com