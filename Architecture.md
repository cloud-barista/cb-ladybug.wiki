## Software

### OS
* OS Version : Ubuntu 18.04
* Container rumtime : Docker 19.03.11
* haproxy v1.7

### Kubernetes
* Supported Version : 1.23.x(default), 1.18.x
* Network CNI
  * Multi-Cloud Type MCKS
    * [Kilo](https://github.com/squat/kilo) v0.3.1 
    * [Canal](https://github.com/projectcalico/canal) (Calico v3.18.5 + Flannel v0.14.0)
  * Single-Cloud Type MCKS
    * [Flannel](https://github.com/flannel-io/flannel) v0.19.0 
    * [Calico](https://github.com/projectcalico/canal) v0.3.1 (beta)
* Cloud-Controller Manager
  * Single-Cloud Type MCKS
    * [AWS cloud provider](https://github.com/kubernetes/cloud-provider-aws/) v1.23.1
    * [Openstack cloud provider](https://github.com/kubernetes/cloud-provider-openstack) v1.23.4

## CB-Ladybug 논리 구성 요소

CB-Ladybug 구성요소들에 대한 논리적 오브젝트 다이어그램입니다.

![Object Diagram](https://user-images.githubusercontent.com/35829386/131611830-a915626b-8906-495f-a2eb-8d16aad1f89c.png)

* MCIS(VMs)는 CB-Tumblebug을 통해 생성되며 credential , vcp (subnet, firewall, security group), keypair(ssh key), machine spec, disk image 등으로 구성됩니다.
* `clsuter` 객체는 `node` 객체를 포함하고 있으며 `node` 객체는 `control-plane` 또는 `wokrer-node` 객체로 분류됩니다.
* `namespace` 객체는 "Cloud-Barista Namespace" 를 의미하며 `cluster` 객체의 속성으로 정의 됩니다.


## 클러스터 런타임 환경

CB-Ladybug는 3가지 종류의 쿠버네티스 클라우드 런타임 환경 모델을 제공합니다.

![runtime model](https://user-images.githubusercontent.com/35829386/132299939-f4b8cbb6-7857-4e71-8d7b-ceb7659c92fd.png)

* 단일 클라우드 모델 : 콘트롤플레인과 워커노드가 단일 클라우드 단일 리전에 배치되는 모델입니다.
* 멀티 클라우드 모델 : 콘트롤플레인과 워커노드가 단일 클라우드 내 멀티 리전에 배치되는 모델입니다.
* 멀티 클라우드 -멀티 리전 모델 : 콘트롤플레인과 워커노드가 멀티 클라우드 - 멀티 리전에 배치되는 모델입니다. 
* 콘트롤플레인은 하나의 리전에만 배치 가능합니다.

## Control-Plane High Availability

CB-Ladybug는 haproxy / nlb (loadbalancer) 2가지의 콘트롤플레인 HA(high availability)를 제공합니다.

![ha](https://user-images.githubusercontent.com/35829386/207750285-f5bd0a43-cd3b-43ed-b28a-6e3c98651dc8.png)



## ETCD topology

CB-Ladybug는 statcked/external 2가지 etcd topology 를 제공합니다.


### Statcked etcd topology
![statcked](https://user-images.githubusercontent.com/35829386/207749753-e43e4004-fd0d-4af1-9767-7ce3a845fa8b.png)

### External etcd topology
![external](https://user-images.githubusercontent.com/35829386/207749819-02945fc5-0186-45b8-92d9-2b87a154e49f.png)

## StorageClass

CB-Ladybug는 NetworkFielSystem StorageClass 지원합니다.

![nfs-storageclass](https://user-images.githubusercontent.com/35829386/207750906-aded1d96-3944-4eff-a2e0-c1739803b6d1.png)



