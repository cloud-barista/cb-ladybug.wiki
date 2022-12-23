## Environments

### Introduction
* cb-MCKS [v0.7.1](https://github.com/cloud-barista/cb-mcks/releases/tag/v0.7.1)
* Using [REST API Scripts](https://github.com/cloud-barista/cb-mcks/wiki/How-to-use-REST-API)
* Period : Nov.21.2022 ~ Dec.7.2022

### Dependencies

* CB-Spider [v0.7.0](https://github.com/cloud-barista/cb-spider/releases/tag/v0.7.0)
* CB-Tumblebug [v0.7.0](https://github.com/cloud-barista/cb-spider/releases/tag/v0.7.0)

### CSP

|CSP              | Regions                |Specifications                             |
|--               |--                      |--                                         |
| **AWS**         |오사카 (ap-northeast-3) |t3.medium                                  |
| **Azure**       |서울 (koreacentral)     |Standard_B2s                               |
| **GCP**         |서울 (asia-northeast3)  |e2-standard-2                              |
| **IBM**         |오사카 (jp-osa)         |bx2-2x8                                    |
| **OpenStack**   |-                       |m1.large                                   |
| **Alibaba**     |싱가폴 (ap-southeast-1) |ecs.s2.small                               |
| **Tencent**     |서울 (ap-seoul)         |S2.MEDIUM4                                 |
| **NCP VPC**     |싱가폴 (sgn)            |SVR.VSVR.HICPU.C004.M008.NET.SSD.B050.G002 |
| **NCP Classic** |한국 (kr)               |SPSVRSTAND000004                           |
| **NHN Cloud**   |평촌 (kr2)              |m2.c4m8                                    |


## Results

|                 | AWS   | Azure | GCP  | IBM  | OpenStack | Alibaba | Tencent | NCP VPC | NCP Classic | NHN Cloud |
|--               | :--:  |:--:   | :--: | :--: | :--:      | :--:    | :--:    | :--:    | :--:        | :--:      | 
| **AWS**         | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **Azure**       | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **GCP**         | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **IBM**         | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **OpenStack**   | -     | -     | -    | -    | O         | -       | -       | -       | -           | -         |
| **Alibaba**     | △     | △     | △    | △    | -         | △       | △       | △       | △           | △         |
| **Tencent**     | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **NCP VPC**     | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **NCP Classic** | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |
| **NHN Cloud**   | O     | O     | O    | O    | -         | △       | O       | O       | O           | O         |

* _Alibaba_ CSP 경우 참고 사항 : cb-MCKS 0.6.x (CB-Spider 0.6.8 / CB-Tumblebug 0.6.3)에서는 정상 테스트 완료 되었으나 CB-Tumblebug v0.7.x 버전의 "Create VM api"를 호출하면  VM 생성 실패(`"message":"no result"`)를 리턴하여 테스트 케이스에서는 제외. 


