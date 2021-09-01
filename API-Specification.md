
- ### CB-MCKS User Interface 종류

  - *CB-MCKS CLI Tool*
    - CB-MCKS는 터미널 환경 사용자를 위한 CLI 도구인 cbadm을 제공한다. 
    - cbadm은 yaml 또는 json 형식의 입출력을 선택적으로 활용이 가능하다.

  - *CB-MCKS REST API* 
    - CB-MCKS는 REST(Representational State Transfer) 환경 개발자를 위한 REST API를 제공한다. 
    - REST API를 위한 별도 라이브러리를 제공하지 않으며, 개발 언어별 REST 표준 라이브러리를 활용할 수 있다.

  - *CB-MCKS Go API*
    - CB-MCKS는 Go 언어 개발자를 위한 Go API를 제공하며, 전용 클라이언트 라이브러리를 제공한다. 
    - Go API는 gRPC(google RPC) 기반으로 개발되었으며, 통신 속도가 빠르고 개발 언어 확장이 가능하다. 

- ### CB-MCKS User Interface and Examples
  | Version | REST API | Go API| CLI Tool | Release Date |  |
  |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
  | v0.4.0           | [[Swagger doc]](https://cloud-barista.github.io/rest-api/v0.4.0/ladybug/)          | [[Examples]](https://github.com/cloud-barista/cb-ladybug/wiki/Go-API-Examples)          | [[CLI Spec]](CLI-Command-Specs) &nbsp;&nbsp;[[Examples]](https://github.com/cloud-barista/cb-ladybug/wiki/CLI-Examples)          | Jun 2021          |           |
  | v0.3.0         | [[Swagger doc]](https://cloud-barista.github.io/rest-api/v0.3.0/ladybug/)          | [[Examples]](https://github.com/cloud-barista/cb-ladybug/wiki/Go-API-Examples)          |  -         |  Dec 2020         |           |

- ### 참고: CB-MCKS 사용자 기능 및 활용 가이드
  - https://github.com/cloud-barista/cb-ladybug/wiki/features-and-usages
