## CB-Ladybug 연동 클라우드 현황 및 시험 정보
v0.4.0 릴리스 타겟: AWS, Azure, GCP

## CB-Ladybug FW 의존성 및 버전
CB-Spider: https://github.com/cloud-barista/cb-spider/releases/tag/v0.3.19  
CB-Tumblebug: https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.3.12

## CB-Ladybug 연동 현황
|CSP|Create Cluster|Delete Cluster|Get Cluster|List Cluster|Add Node|Remove Node|Get Node|List Node|
|---|---|---|---|---|---|---|---|---|
|AWS|PASS|PASS|PASS|PASS|PASS|PASS|PASS|PASS|
|Azure|PASS|PASS|PASS|PASS|PASS|PASS|PASS|PASS|
|GCP|PASS|PASS|PASS|PASS|PASS|PASS|PASS|PASS|

비고: Azure의 경우 느린 VM 생성 및 삭제 속도를 보임

## Test Scripts
https://github.com/cloud-barista/cb-ladybug/tree/master/docs/test