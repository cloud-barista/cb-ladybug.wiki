## Networking and Network Policy 

* [Canal](https://projectcalico.docs.tigera.io/getting-started/kubernetes/flannel/flannel)은 Flannel과 Calico를 통합하여 네트워킹 및 네트워크 폴리시를 제공합니다.
* [Flannel](https://github.com/flannel-io/flannel#deploying-flannel-manually)은 쿠버네티스와 함께 사용할 수 있는 오버레이 네트워크 제공자입니다.

## Service Discovery

* [CoreDNS](https://coredns.io/)는 유연하고 확장 가능한 DNS 서버로, 파드를 위한 클러스터 내 DNS로 [설치](https://github.com/coredns/deployment/tree/master/kubernetes)할 수 있습니다.

## Visualization & Control

* [Dashboard](https://github.com/kubernetes/dashboard#kubernetes-dashboard)는 쿠버네티스를 위한 대시보드 웹 인터페이스입니다.
[Weave Scope](https://www.weave.works/documentation/scope-latest-installing/#k8s)는 컨테이너, 파드, 서비스 등을 그래픽으로 시각화하는 도구입니다. 

## Infrastructure
* [KubeVirt](https://kubevirt.io/user-guide/#/installation/installation)는 쿠버네티스에서 가상 머신을 실행하기 위한 애드온입니다. 일반적으로 베어 메탈 클러스터에서 실행합니다.
[node problem detector](https://github.com/kubernetes/node-problem-detector)는 리눅스 노드에서 실행되며, 시스템 이슈를 [이벤트](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/) 또는 [노드 컨디션](https://kubernetes.io/ko/docs/concepts/architecture/nodes/#condition) 형태로 보고합니다.
