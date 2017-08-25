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

The son-gkeeper REST API endpoint are coded in [these](https://github.com/sonata-nfv/son-gkeeper/tree/master/son-gtkapi/routes) files. This page gives an overview of implemented REST API commands.

The base `URL` used throughout this documentation (`<base URL>` from here on) is in the form of `http://<service platform url>/api/v2`. 

## Authentication

### `/users`

#### GET

* Request:
```
curl -X GET <base URL>/users -H 'authorization:bearer <token>'
```

* Response
When the autorization token used belongs to a user of type `admin`, a list of all users is presented
```
[
    {
        "created_at": "2017-08-25T13:16:12+00:00", 
        "email": "demo.user@email.com", 
        "first_name": "Demo", 
        "last_name": "User", 
        "user_type": "developer", 
        "username": "demo", 
        "uuid": "c4584602-090e-4f05-9022-4ebfa88508d8"
    }, 
    {
        "created_at": "2017-08-25T13:16:07+00:00", 
        "email": "sonata.admin@email.com", 
        "first_name": "Admin", 
        "last_name": "Default", 
        "user_type": "admin", 
        "username": "sonata", 
        "uuid": "d60af432-25bd-47b9-83f2-4396e3b202f2"
    }, 
    {
        "created_at": "2017-08-25T13:17:22+00:00", 
        "email": "sonata-1503667042@sonata-nfv.eu", 
        "user_type": "developer", 
        "username": "sonata-1503667042", 
        "uuid": "771123c8-c860-4e97-8be1-0fe35e52a685"
    }
]
```
When the autorization token used belongs to a user that has not been created with type `admin`, only this user's data is presented
```
{
    "created_at": "2017-08-25T13:17:22+00:00", 
    "email": "sonata-1503667042@sonata-nfv.eu", 
    "user_type": "developer", 
    "username": "sonata-1503667042", 
    "uuid": "771123c8-c860-4e97-8be1-0fe35e52a685"
}
```

### `/restapi/datacenter/<dc_label>`

#### GET

* Request:
```
curl -X GET http://127.0.0.1:5001/restapi/datacenter/datacenter1
```

* Response
```
{
    "internalname": "dc1",
    "label": "datacenter1",
    "metadata": {},
    "n_running_containers": 0,
    "switch": "dc1.s1"
}
```

## Compute 
### `/restapi/compute` and `/restapi/compute/<dc_label>`

#### GET
* Request:
```
 curl -X GET http://127.0.0.1:5001/restapi/compute
```

* Response
```
[
    [
        "vnf2",
        {
            "cpu_period": null,
            "cpu_quota": -1,
            "cpu_shares": null,
            "cpuset": null,
            "datacenter": "cvim1",
            "docker_network": "172.17.0.3",
            "flavor_name": "tiny",
            "id": "41a22d8621a9de28f849df07141b491c47842f4b3238080558089e560ed37e42",
            "image": "ubuntu",
            "mem_limit": null,
            "memswap_limit": null,
            "name": "vnf2",
            "network": [
                {
                    "dc_portname": "dc1.s1-eth2",
                    "intf_name": "vnf2-eth0",
                    "ip": "10.0.0.4",
                    "mac": "ba:68:19:2e:f6:f9",
                    "status": "MISSING",
                    "up": false
                }
            ],
            "short_id": "41a22d8621a9",
            "state": {
                "Dead": false,
                "Error": "",
                "ExitCode": 0,
                "FinishedAt": "0001-01-01T00:00:00Z",
                "OOMKilled": false,
                "Paused": false,
                "Pid": 15400,
                "Restarting": false,
                "Running": true,
                "StartedAt": "2017-03-23T15:32:19.127081166Z",
                "Status": "running"
            }
        }
    ],
    [
        "vnf1",
        {
            "cpu_period": null,
            "cpu_quota": -1,
            "cpu_shares": null,
            "cpuset": null,
            "datacenter": "cvim1",
            "docker_network": "172.17.0.2",
            "flavor_name": "tiny",
            "id": "48c52260319bf3142917e0df8301ed38f4ed13f939164448618db027f81e5c2b",
            "image": "ubuntu",
            "mem_limit": null,
            "memswap_limit": null,
            "name": "vnf1",
            "network": [
                {
                    "dc_portname": "dc1.s1-eth1",
                    "intf_name": "vnf1-eth0",
                    "ip": "10.0.0.2",
                    "mac": "7a:ee:4d:0d:3d:fa",
                    "status": "MISSING",
                    "up": false
                }
            ],
            "short_id": "48c52260319b",
            "state": {
                "Dead": false,
                "Error": "",
                "ExitCode": 0,
                "FinishedAt": "0001-01-01T00:00:00Z",
                "OOMKilled": false,
                "Paused": false,
                "Pid": 15200,
                "Restarting": false,
                "Running": true,
                "StartedAt": "2017-03-23T15:30:43.873147835Z",
                "Status": "running"
            }
        }
    ]
]
```

### `/restapi/compute/<dc_label>/<compute_name>`

#### GET
* Request:
```
curl -X GET http://127.0.0.1:5001/restapi/compute/cvim1/vnf1
```

* Response
```
{
    "cpu_period": null,
    "cpu_quota": -1,
    "cpu_shares": null,
    "cpuset": null,
    "datacenter": "cvim1",
    "docker_network": "172.17.0.2",
    "flavor_name": "tiny",
    "id": "48c52260319bf3142917e0df8301ed38f4ed13f939164448618db027f81e5c2b",
    "image": "ubuntu",
    "mem_limit": null,
    "memswap_limit": null,
    "name": "vnf1",
    "network": [
        {
            "dc_portname": "dc1.s1-eth1",
            "intf_name": "vnf1-eth0",
            "ip": "10.0.0.2",
            "mac": "7a:ee:4d:0d:3d:fa",
            "status": "MISSING",
            "up": false
        }
    ],
    "short_id": "48c52260319b",
    "state": {
        "Dead": false,
        "Error": "",
        "ExitCode": 0,
        "FinishedAt": "0001-01-01T00:00:00Z",
        "OOMKilled": false,
        "Paused": false,
        "Pid": 15200,
        "Restarting": false,
        "Running": true,
        "StartedAt": "2017-03-23T15:30:43.873147835Z",
        "Status": "running"
    }
}
```

#### PUT
* Request:
```
curl -X PUT http://127.0.0.1:5001/restapi/compute/cvim1/new_vnf -H 'Content-Type: application/json' -d '{"image":"ubuntu:trusty", "network":"(id=input,ip=10.0.0.1/24),(id=output,ip=20.0.0.1/24)"}'
```

* Response
```
{
    "cpu_period": null,
    "cpu_quota": -1,
    "cpu_shares": null,
    "cpuset": null,
    "datacenter": "cvim1",
    "docker_network": "172.17.0.2",
    "flavor_name": "tiny",
    "id": "35bc406b2751531e06e9a39ffc1e296a8f0da8faca898757b59184d1c8fb960c",
    "image": "ubuntu:trusty",
    "mem_limit": null,
    "memswap_limit": null,
    "name": "new_vnf",
    "network": [
        {
            "dc_portname": "dc1.s1-eth1",
            "intf_name": "input",
            "ip": "10.0.0.1",
            "mac": "e2:bf:6e:60:c2:99",
            "status": "OK",
            "up": true
        },
        {
            "dc_portname": "dc1.s1-eth2",
            "intf_name": "output",
            "ip": "20.0.0.1",
            "mac": "ea:85:23:61:7c:0b",
            "status": "OK",
            "up": true
        }
    ],
    "short_id": "35bc406b2751",
    "state": {
        "Dead": false,
        "Error": "",
        "ExitCode": 0,
        "FinishedAt": "0001-01-01T00:00:00Z",
        "OOMKilled": false,
        "Paused": false,
        "Pid": 19229,
        "Restarting": false,
        "Running": true,
        "StartedAt": "2017-03-23T15:57:17.783687765Z",
        "Status": "running"
    }
}
```

#### DELETE
* Request:
```
curl -X DELETE http://127.0.0.1:5001/restapi/compute/cvim1/vnf1
```

* Response
```
true
```

### `/restapi/compute/resources/<dc_label>/<compute_name>`

#### PUT

Control the resource allocation of docker containers, using the same parameters as the docker update command:
[docker HTTP API](https://docker-py.readthedocs.io/en/stable/api.html#module-docker.api.container)

 * methods: `PUT`

 * parameters: `blkio_weight`, `cpu_period`, `cpu_quota`, `cpu_shares`, `cpuset_cpus`,
                        `cpuset_mems`, `mem_limit`, `mem_reservation`, `memswap_limit`,
                        `kernel_memory`, `restart_policy`
 * _special_ parameters: `cpu_bw` (value between 0 and 1 to indicate the percentage of cpu time allocated to this vnf, cpu_quota is derived from this.)

# Build and install
 (Instructions and specs for deployment and configuration)




[1]: http://sonata-nfv.eu/sites/default/files/sonata/public/content-files/deliverables/SONATA%20D4.1%20Orchestrator%20Prototype.pdf
[2]: http://www.docker.com