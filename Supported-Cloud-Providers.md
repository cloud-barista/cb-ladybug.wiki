## Supported

### Multi-Cloud Type MCKS
 
 | Provider                       | CSP codes | Version                      | 제약사항                                        |
  |--------------------------------|-----------|------------------------------|-----------------------------------------------|
  | Amazon Web Services            | AWS       | v0.3.0 (espresso) or later   |                                               |
  | Google Cloud Platform          | GCP       | v0.3.0 (espresso) or later   |                                               |
  | Microsoft Azure                | AZURE     | v0.4.0 (cafe mocha) or later |                                               |
  | Openstack                      | OPENSTACK | v0.5.0 (affogato) or later   |                                               |
  | Alibaba Cloud                  | ALIBABA   | v0.5.0 (affogato) or later   |                                               |
  | Tencent Cloud                  | TENCENT   | v0.5.0 (affogato) or later   |                                               |
  | IBM Cloud                      | IBM       | v0.6.0 (cafe latte) or later |NLB 미지원                                       |
  | Cloudit                        | CLOUDIT   | v0.6.0 (cafe latte) or later |                                               |
  | Naver Cloud Platform (Classic) | NCP       | v0.7.0 (cortado) or later    |NLB 미지원 <br> Security Group은 콘솔로 미리 생성 필수 |
  | Naver Cloud Platform (VPC)     | NCPVPC    | v0.7.0 (cortado) or later    |NLB사용시 SGN(싱가포르), JPN(일본) 리전만 사용 가능 <br> spec에 disk정보 포함되어있어 rootDisk관련 설정 불가  |
  | NHN Cloud                      | NHNCLOUD  | v0.7.0 (cortado) or later    |기본으로 생성된 Default Network 는 삭제하지 말아야함    |
​

### Single-Cloud Type MCKS

  | Provider                   | CSP codes | Version           |
  |----------------------------|-----------|-------------------|
  | Amazon Web Services        | AWS       | under development |
  | Openstack                  | OPENSTACK | under development |
  | Naver Cloud Platform (VPC) | NCPVPC    | under development |



## Plan

### Single-Cloud Type MCKS

  | Provider              | CSP codes | Version           |
  |-----------------------|-----------|-------------------|
  | NHN Cloud             | NHNCLOUD  |                   |
