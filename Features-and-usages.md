***
### [CB-Ladybug 활용 개요]
***

<p align="center">
<img src="https://user-images.githubusercontent.com/25163268/129825854-86375fc2-ee55-458a-973a-f98f1af69d35.png" width="800" alt=""MCKS개요도" />
<br>
<b>그림: MCKS(Multi-Cloud Kubernetes Service) 개요도</b>
</p>


그림에서 보는 바와 같이, CB-Ladybug를 이용하여 멀티클라우드 상에 애플리케이션 실행환경인 쿠버네티스 클러스터를 생성할 수 있으며, 사용자는 해당 쿠버네티스 클러스터에 접근하여 기존과 동일한 방식으로 쿠버네티스 클러스터를 활용할 수 있다.

***

CB-Ladybug의 구동을 위해서는 먼저 CB-Spider와 CB-Tumblebug의 설치가 필요하고, 멀티클라우드 연결을 위한 연결 설정 정보 등록이나 네임스페이스 생성 등 몇 가지 사전 작업이 필요하다. CB-Spider와 CB-Tumblebug에서 생성해야 할 항목들에 관한 상세한 내용은 아래 링크를 통해 확인할 수 있다.
* [CB-Spider's features and usages](https://github.com/cloud-barista/cb-spider/wiki/features-and-usages)
* [CB-Tumblebug's features and usages](https://github.com/cloud-barista/cb-tumblebug/wiki/features-and-usages)

상기 사전 작업은 아래의 설명을 통해 비교적 간단히 수행해볼 수 있다.
* [클라우드 연결 정보 등록](https://github.com/cloud-barista/cb-ladybug/tree/master/docs/test#cloud-connection-info-%EB%93%B1%EB%A1%9D)
* [네임스페이스 생성](https://github.com/cloud-barista/cb-ladybug/tree/master/docs/test#namespace-%EB%93%B1%EB%A1%9D)

***

### 1. 멀티클라우드 쿠버네티스 클러스터 생성

* 사용자는 쿠버네티스 클러스터를 구성할 노드들의 실제 영역 설정 정보(클라우드 연결 정보)와 각 노드들의 사양(Spec), 수량, 그리고 쿠버네티스 CNI 정보 등을 제공하여 멀티클라우드 쿠버네티스 클러스터를 생성할 수 있다.
* API 활용 예시
  * REST API: Create a Cluster
    ```
    # 연결 정보(config-aws-ap-northeast-1, config-aws-ap-northeast-2) 및 네임스페이스(cb-ladybug-ns) 사전 등록 완료
    # 아마존 AWS의 ap-northeast-2에 쿠버네티스 클러스터의 컨트롤 플레인 노드 1개와 워커 노드 1개, 그리고 ap-northeast-1에 워커 노드 1개로 구성된 쿠버네티스 클러스터 생성 요청

    $ curl -sX POST http://localhost:8080/ladybug/ns/cb-ladybug-ns/clusters \
      -H 'Content-Type: application/json' \
      -d '{ 
          "name": "cluster-01",                                                         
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
              "connection": "config-aws-ap-northeast-2",                                
              "count": 1, 
              "spec": "t2.medium" 
              } 
          ], 
          "worker": [
              { 
              "connection": "config-aws-ap-northeast-1", 
              "count": 1, 
              "spec": "t2.small" 
              },
              { 
              "connection": "config-aws-ap-northeast-2", 
              "count": 1, 
              "spec": "t2.small" 
              } 
          ]
      }
    ```

### 2. 멀티클라우드 쿠버네티스 클러스터 목록 확인

### 3. 멀티클라우드 쿠버네티스 클러스터에 노드 추가

### 4. 멀티클라우드 쿠버네티스 클러스터에서 노드 목록 확인

### 5. 멀티클라우드 쿠버네티스 클러스터에서 노드 정보 확인

### 6. 멀티클라우드 쿠버네티스 클러스터에서 노드 삭제

### 7. 멀티클라우드 쿠버네티스 클러스터에 연결

