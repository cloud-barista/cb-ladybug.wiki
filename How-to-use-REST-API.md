
## Create a cluster

```
curl -sX POST -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters  -d @- <<EOF
{
  "name": "<Cluster Name>",
  "config": {
    "kubernetes": {
      "networkCni": "<Network CNI addon>",
      "podCidr": "<Pod CIDR>",
      "serviceCidr": "<Service CIDR>",
      "serviceDnsDomain": "<Service DNS Domain>"
    }
  },
  "controlPlane": [
    {
      "connection": "<Connection info. Name>",
      "count": <Node Count>,
      "spec": "<CSP Machine Spec.>"
    }
  ],
  "worker": [
    {
      "connection": "<Connection info. Name>",
      "count": <Node Count>,
      "spec": "<CSP Machine  Spec.>"
    }
  ]
}
EOF
```

* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름

* Values
  * Network CNI addon : "kilo", "canal"
  * Pod CIDR : K8s Pod CIDR _(default)_ 10.244.0.0/16
  * Service CIDR : K8s Service CIDR _(default)_ 10.96.0.0/12
  * Service DNS Domain : Service 기본 도메인 이름  _(default)_ cluster.local
  * Connection info. Name : Cloud-Barista Cloud Connection Info.
  * Node Count : 생성할 노드 갯수 _(ex.)_ 1,3,5, ...
  * CSP Machine Sepc. : CSP별 VM 인스턴스 타입  _(ex.)_ t2.medium, n1-standard-2, Standard_B2s, ..

* Example
```
$ curl -sX POST -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters  -d @- <<EOF
{
  "name": "mcks-cluster",
  "config": {
    "kubernetes": {
      "networkCni": "kilo",
      "podCidr": "10.244.0.0/16",
      "serviceCidr": "10.96.0.0/12",
      "serviceDnsDomain": "cluster.local"
    }
  },
  "controlPlane": [
    {
      "connection": "config-aws-ap-northeast-1",
      "count": 1,
      "spec": "t2.medium"
    }
  ],
  "worker": [
    {
      "connection": "config-gcp-asia-northeast3",
      "count": 3,
      "spec": "n1-standard-2"
    }
  ]
}
EOF
```

## Get a cluster

```
curl -sX GET -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}
```

* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름

* Example
```
$ curl -sX GET -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters/mcks-cluster
```


## Get clusters

```
curl -sX GET -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters
```

* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름

* Example

```
$ curl -sX GET -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters
```


## Delete a cluster

```
curl -sX DELETE -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}
```

* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름

* Example

```
$ curl -sX DELETE -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters/mcks-cluster
```

## Add a Node
> only worker node

```
curl -sX POST -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}/nodes -d @- <<EOF
{
  "worker": [
    {
      "connection": "<Connection info. Name>",
      "count": <Node Count>,
      "spec": "<CSP Machine Sepc>"
    }
  ]
}
EOF
```

* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름
* Values
  * Connection info. Name : Cloud-Barista Cloud Connection Info.
  * Node Count : 추가할 노드 갯수 _(ex.)_ 1,3,5, ...
  * CSP Machine Sepc. : CSP별 VM 인스턴스 타입  _(ex.)_ t2.medium, n1-standard-2, Standard_B2s, ..


* Example

```
$ curl -sX POST -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters/mcks-cluster/nodes -d @- <<EOF
{
  "worker": [
    {
      "connection": "config-azure-koreacentral",
      "count": 1,
      "spec": "Standard_B2s"
    }
  ]
}
EOF
```

## Get a Node

```
curl -sX GET -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}/nodes/${NODE_NAME}
```
* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름
  * NODE_NAME : 노드 이름

* Example

```
$ curl -sX GET -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters/mcks-cluster/nodes/mcks-cluster-worker-1-asefv
```


## Get Nodes

```
curl -sX GET -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}/nodes
```
* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름

* Example

```
$ curl -sX GET -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/mcks-demo-ns/clusters/mcks-cluster/nodes
```

## Remove a Node 
> only worker node

```
curl -sX DELETE -H "Content-Type: application/json" ${BASE_URL}/ns/${NAMESPACE_NAME}/clusters/${CLUSTER_NAME}/nodes/${NODE_NAME}
```
* URL
  * BASE_URL : MCKS Root URL
  * NAMESPACE_NAME : Cloud-Barista 네임스페이스 이름
  * CLUSTER_NAME : MCKS 클러스터 이름
  * NODE_NAME : 노드 이름

* Example

```
$ curl -sX DELETE -H "Content-Type: application/json" http://localhost:8080/ladybug/ns/demo-ns/clusters/mcks-cluster/nodes/mcks-cluster-worker-1-asefv
```
