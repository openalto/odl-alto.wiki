## Installation

This plugin is still an on-going work. The official release has not included it yet.

To try it, you should download the latest [pre-released patch](https://github.com/openalto/odl-alto/releases) and follow the instruction to install it into a pre-installed OpenDaylight Oxygen-SR4 release.

## Prepare

Before trying this plugin, you should set up at least one BGP-LS session with your BGP speaker.

## Install Auto Map Features

To try out the alto-auto-maps plugin, you should install the following features in order:

``` bash
opendaylight-user@root>feature:install odl-alto-core
opendaylight-user@root>feature:install odl-alto-simpleird
opendaylight-user@root>feature:install odl-alto-manual-maps                                                                     
opendaylight-user@root>feature:install odl-alto-auto-maps
```

## Auto Map Configuration

You can use the Restconf API to create a new network map as follows:

``` http
PUT /restconf/config/alto-auto-maps:config-context/00000000-0000-0000-0000-000000000000/network-map-config/igp-bgp-networkmap HTTP/1.1
Host: localhost:8181
Content-Type: application/json

{
  "network-map-config": {
    "resource-id": "igp-bgp-networkmap",
    "bgp-params": {
      "bgp-rib": [
        {
          "rib-id": "alto-tcdn-ls",
          "bgp-ls": true
        }
      ]
    },
    "first-hop-cluster-algorithm": {
      "inspect-igp": true,
      "inspect-internal-link": false
    }
  }
}
```

In the configuration above, you should replace `igp-bgp-networkmap` with your own resource id, and replace `alto-tcdn-ls` with your own BGP-LS protocol instance id (you should have configured one in the [Prepare Stage](#prepare)).

Similarly, you can create a new cost map depending on the network map above:

``` http
PUT /restconf/config/alto-auto-maps:config-context/00000000-0000-0000-0000-000000000000/cost-map-config/igp-bgp-hopcount-costmap HTTP/1.1
Host: localhost:8181
Content-Type: application/json

{
  "cost-map-config": {
    "resource-id": "igp-bgp-hopcount-costmap",
    "dependent-network-map": "igp-bgp-networkmap",
    "bgp-params": {
      "alternative-bgp-rib": [
        {
          "rib-id": "alto-tcdn-ls",
          "bgp-ls": true
        }
      ]
    },
    "cost-type": [
      {
        "cost-mode": "numerical",
        "cost-metric": "hopcount"
      }
    ]
  }
}
```

Now you can try to access the default IRD of the ALTO server:

``` http
GET /alto/simpleird/default HTTP/1.1
Host: localhost:8181
Accept: application/alto-directory+json,application/alto-error+json

HTTP/1.1 200 OK
Content-Type: application/alto-directory+json

{
  "meta": {
    "cost-types": {}
  },
  "resources": {
    "igp-bgp-hopcount-costmap": {
      "media-type": "application/alto-costmap+json",
      "uri": "http://0:0:0:0:0:0:0:1:8181/alto/costmap/igp-bgp-hopcount-costmap",                                         
      "uses": [
        "igp-bgp-networkmap"
      ]
    },
    "igp-bgp-networkmap": {
      "media-type": "application/alto-networkmap+json",
      "uri": "http://0:0:0:0:0:0:0:1:8181/alto/networkmap/igp-bgp-networkmap"                                             
    }
  }
}
```

You will see that two ALTO information resources have been created. You can use their `uri` to access them now.

``` http
GET /alto/networkmap/igp-bgp-networkmap HTTP/1.1
Host: localhost:8181
Accepts: application/alto-networkmap+json

HTTP/1.1 200 OK
Content-Type: application/alto-networkmap+json

{
  "meta": {
    "vtag": {
      "resource-id": "igp-bgp-networkmap",
      "tag": "ea6f535e95f64575a6a5c78e85e62a64"
    }
  },
  "network-map": {
    "PID100:0:0:a0a0a02": {
      "ipv4": [
        "12.12.12.0/30",
        "26.26.26.0/30",
        "4.4.4.0/24",
        "14.14.14.0/30",
        "45.45.45.0/30",
        "10.10.10.6/32",
        "10.10.10.5/32",
        "10.10.10.4/32",
        "25.25.25.0/30",
        "10.10.10.1/32",
        "5.5.5.0/24",
        "46.46.46.0/30"
      ]
    },
    "PID100:0:0:a0a0a03": {
      "ipv4": [
        "10.10.10.3/32"
      ]
    },
    "PID100:0:0:a0a0a04": {
      "ipv4": [
        "12.12.12.0/30",
        "26.26.26.0/30",
        "4.4.4.0/24",
        "14.14.14.0/30",
        "45.45.45.0/30",
        "10.10.10.6/32",
        "10.10.10.5/32",
        "10.10.10.4/32",
        "25.25.25.0/30",
        "10.10.10.1/32",
        "5.5.5.0/24",
        "46.46.46.0/30"
      ]
    },
    "PID100:0:0:a0a0a07": {
      "ipv4": [
        "10.10.10.7/32"
      ]
    },
    "PID100:0:0:a0a0a08": {
      "ipv4": [
        "81.81.81.0/30",
        "8.8.8.0/24",
        "10.10.10.8/32",
        "11.11.11.0/24",
        "10.10.10.11/32"
      ]
    },
    "PID100:0:1:a0a0a01": {
      "ipv4": [
        "10.10.10.1/32"
      ]
    },
    "PID100:0:1:a0a0a02": {
      "ipv4": [
        "79.79.79.0/30",
        "29.29.29.0/30",
        "81.81.81.0/30",
        "10.10.10.7/32",
        "8.8.8.0/24",
        "10.10.10.8/32",
        "11.11.11.0/24",
        "89.89.89.0/30",
        "39.39.39.0/30",
        "10.10.10.3/32",
        "90.90.90.0/30",
        "40.40.40.0/30",
        "10.10.10.11/32"
      ]
    },
    "PID100:0:1:a0a0a04": {
      "ipv4": [
        "79.79.79.0/30",
        "4.4.4.0/24",
        "29.29.29.0/30",
        "81.81.81.0/30",
        "10.10.10.7/32",
        "8.8.8.0/24",
        "10.10.10.8/32",
        "11.11.11.0/24",
        "10.10.10.4/32",
        "89.89.89.0/30",
        "39.39.39.0/30",
        "10.10.10.3/32",
        "90.90.90.0/30",
        "40.40.40.0/30",
        "10.10.10.11/32"
      ]
    },
    "PID100:0:1:a0a0a05": {
      "ipv4": [
        "5.5.5.0/24",
        "10.10.10.5/32"
      ]
    },
    "PID100:0:1:a0a0a06": {
      "ipv4": [
        "10.10.10.6/32"
      ]
    }
  }
}
```

``` http
GET /alto/costmap/igp-bgp-hopcount-costmap HTTP/1.1
Host: localhost:8181
Accepts: application/alto-costmap+json

HTTP/1.1 200 OK
Content-Type: application/alto-costmap+json

{
  "cost-map": {
    "PID100:0:0:a0a0a02": {
      "PID100:0:0:a0a0a03": "2",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "1",
      "PID100:0:0:a0a0a08": "1",
      "PID100:0:1:a0a0a01": "1",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "1",
      "PID100:0:1:a0a0a06": "1"
    },
    "PID100:0:0:a0a0a03": {
      "PID100:0:0:a0a0a02": "2",
      "PID100:0:0:a0a0a04": "2",
      "PID100:0:0:a0a0a07": "3",
      "PID100:0:0:a0a0a08": "2",
      "PID100:0:1:a0a0a01": "2",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "3",
      "PID100:0:1:a0a0a06": "3"
    },
    "PID100:0:0:a0a0a04": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "2",
      "PID100:0:0:a0a0a07": "1",
      "PID100:0:0:a0a0a08": "1",
      "PID100:0:1:a0a0a01": "1",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "1",
      "PID100:0:1:a0a0a06": "1"
    },
    "PID100:0:0:a0a0a07": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "3",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a08": "2",
      "PID100:0:1:a0a0a01": "2",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "0",
      "PID100:0:1:a0a0a06": "0"
    },
    "PID100:0:0:a0a0a08": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "2",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "2",
      "PID100:0:1:a0a0a01": "1",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "2",
      "PID100:0:1:a0a0a06": "2"
    },
    "PID100:0:1:a0a0a01": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "2",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "2",
      "PID100:0:0:a0a0a08": "1",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "2",
      "PID100:0:1:a0a0a06": "2"
    },
    "PID100:0:1:a0a0a02": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "1",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "1",
      "PID100:0:0:a0a0a08": "1",
      "PID100:0:1:a0a0a01": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "1",
      "PID100:0:1:a0a0a06": "1"
    },
    "PID100:0:1:a0a0a04": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "1",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "1",
      "PID100:0:0:a0a0a08": "1",
      "PID100:0:1:a0a0a01": "1",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a05": "1",
      "PID100:0:1:a0a0a06": "1"
    },
    "PID100:0:1:a0a0a05": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "3",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "0",
      "PID100:0:0:a0a0a08": "2",
      "PID100:0:1:a0a0a01": "2",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a06": "0"
    },
    "PID100:0:1:a0a0a06": {
      "PID100:0:0:a0a0a02": "1",
      "PID100:0:0:a0a0a03": "3",
      "PID100:0:0:a0a0a04": "1",
      "PID100:0:0:a0a0a07": "0",
      "PID100:0:0:a0a0a08": "2",
      "PID100:0:1:a0a0a01": "2",
      "PID100:0:1:a0a0a02": "1",
      "PID100:0:1:a0a0a04": "1",
      "PID100:0:1:a0a0a05": "0"
    }
  },
  "meta": {
    "cost-type": {
      "cost-metric": "hopcount",
      "cost-mode": "numerical"
    },
    "dependent-vtags": [
      {
        "resource-id": "igp-bgp-networkmap",
        "tag": "ea6f535e95f64575a6a5c78e85e62a64"
      }
    ],
    "vtag": {
      "resource-id": "igp-bgp-hopcount-costmap",
      "tag": "c3e7e89f5b464cc38ae7ef572c0b72f2"
    }
  }
}
```

## Missing Features

Again, this plugin is still on development. The ALTO information resource generated by this plugin is incomplete:

- The `capabilities` field in the IRD is missing;
- The filtered ALTO maps may have some issues.

And some ALTO mechanisms are still missing:

- The first-hop network map MUST be generated based on the BGP-LS RIB right now. Therefore, some non-endpoint CIDRs will be included in the generated network map. We are working on generating a cleanup network map based on the BGP RIB.
- The cost map may not be updated correctly when the network map changes.

We will release the new patches to complete the missing features. If you have any other questions, please feel free to let us know.