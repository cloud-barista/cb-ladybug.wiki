# Sequence Diagrams

* [Initialize cloud connection info.](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/cloud-barista/cb-ladybug/master/docs/design/init-cloud-connection.puml)

![Initialize cloud connection info.](https://user-images.githubusercontent.com/35829386/131612297-b81c2b20-1dbd-43c3-b946-1c9f7559be57.png)

* [Create a cluster](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/cloud-barista/cb-ladybug/master/docs/design/cluster-create.puml)

![Create a cluster](https://user-images.githubusercontent.com/35829386/131612632-989ba0e1-664b-4238-a98a-8a1dea1126e2.png)

*[Delete a cluster](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/cloud-barista/cb-ladybug/master/docs/design/cluster-delete.puml)

![Delete a cluster](https://user-images.githubusercontent.com/35829386/131612838-5daedeb5-d38e-4a56-8480-a7152baebf21.png)

* [Add nodes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/cloud-barista/cb-ladybug/master/docs/design/nodes-add.puml)

![Remove a node](https://user-images.githubusercontent.com/35829386/131613214-38e71af8-69da-4d8d-b818-7f0a025c1421.png)

* [Remove a node](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/cloud-barista/cb-ladybug/master/docs/design/node-remove.puml)

![Remove a node](https://user-images.githubusercontent.com/35829386/131613422-54ed73a7-3791-43e0-bcaf-11c43f822eea.png)

## Object Diagram

![Object Diagram](https://user-images.githubusercontent.com/35829386/131611830-a915626b-8906-495f-a2eb-8d16aad1f89c.png)

## Entity Sheet

### Key
```
/ns/{namespace}/clusters/{cluster}
```

### Value
```
  {
    kind: "Cluster",
    name: "",
    status: "",
    uid: "",
    mcis: "",
    namespace: "",
    clusterConfig: "",
    cpLeader: "",
    networkCni: "",
    nodes: [
      {
        name: "",
        credential: "",
        publicIp: "",
        uid: "",
        role: "control-plane",
        spec: "",
        csp: "",
      },
      {
        name: "",
        credential: "",
        publicIp: "",
        uid: "",
        role: "worker",
        spec: "",
        csp: "",
      },
      ...
    ]
  }
```

### Cluster
> 클러스터 정보

|속성           |이름                         |타입   |비고                                   |
|---            |---                          |---    |---                                    |
|kind           |종류                         |string |Cluster                                |
|name           |클러스터 명                  |string |                                       |
|status         |클러스터 상태정보            |string |created/provisioning/completed/failed  |
|uid            |클러스터 uid                 |string |uuid                                   |
|mcis           |MCIS 명                      |string |                                       |
|namespace      |MCIS 네임스페이스            |string |                                       |
|clusterConfig  |클러스터 연결정보            |string |Kubernetes 인 경우 kubeconfig.yaml     |
|cpLeader       |control plane leader 노드명  |string |                                       |
|networkCni     |network CNI 정보             |string |                                       |


### Node
> 클러스터의 노드 정보

|속성           |이름               |타입   |비고                 |
|---            |---                |---    |---                  |
|kind           |종류               |string |Node                 |
|name           |노드명             |string |mcis vm 이름과 동일  |
|credential     |private key        |string |                     |
|publicIp       |공인 IP            |string |                     |
|uid            |노드 uid           |string |uuid                 |
|role           |역할               |string |control-plane/worker |
|spec           |spec               |string |                     |
|csp            |csp 정보           |string |                     |

