## Software

### OS
* OS Version : Ubuntu 18.04
* Container rumtime : Docker 19.03.11
* haproxy v1.7

### Kubernetes
* Version : 1.18.9
* Network CNI
  * [Kilo](https://github.com/squat/kilo) v0.3.1 
  * [Canal](https://github.com/projectcalico/canal) (Calico v3.18.5 + Flannel v0.14.0)


## MCKS 논리 구성 요소

MCKS 구성요소들에 대한 논리적 오브젝트 다이어그램입니다.

![Object Diagram](https://user-images.githubusercontent.com/35829386/131611830-a915626b-8906-495f-a2eb-8d16aad1f89c.png)

* MCIS(VMs)는 CB-Tumblebug을 통해 생성되며 credential , vcp (subnet, firewall, security group), keypair(ssh key), machine spec, disk image 등으로 구성됩니다.
* `clsuter` 객체는 `node` 객체를 포함하고 있으며 `node` 객체는 `control-plane` 또는 `wokrer-node` 객체로 분류됩니다.
* `namespace` 객체는 "Cloud-Barista Namespace" 를 의미하며 `cluster` 객체의 속성으로 정의 됩니다.


## 클러스터 런타임 환경

MCKS는 3가지 종류의 쿠버네티스 클라우드 런타임 환경 모델을 제공합니다.

![runtime model](https://user-images.githubusercontent.com/35829386/132299939-f4b8cbb6-7857-4e71-8d7b-ceb7659c92fd.png)

* 단일 클라우드 모델 : 콘트롤플레인과 워커노드가 단일 클라우드 단일 리전에 배치되는 모델입니다.
* 멀티 클라우드 모델 : 콘트롤플레인과 워커노드가 단일 클라우드 내 멀티 리전에 배치되는 모델입니다.
* 멀티 클라우드 -멀티 리전 모델 : 콘트롤플레인과 워커노드가 멀티 클라우드 - 멀티 리전에 배치되는 모델입니다. 
* 콘트롤플레인은 하나의 리전에만 배치 가능합니다.

## 콘트롤플레인 High Availability 구성

MCKS 는 haproxy 를 활용하여 콘트롤플레인 HA(high availability)를 제공합니다.

![mcks cluster HA](https://user-images.githubusercontent.com/35829386/132300345-3ab3b8e7-64c1-4228-abcc-485b5b0e78ab.png)

