## Prerequisites
 * 추가할 csp에 계정 생성 및 필요한 credential 생성
    * [https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config](https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config) 참고
​
 * 사용할 region 및 spec 정보 확인
    * [https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env) 참고


## 소스 수정

신규 CSP 지원 시 아래와 같이 소스 코드 및 테스트 스크립트를 수정합니다.

* 소스 코드
  * src/core/app/const.go : CSP 상수 추가합니다.
  * src/core/model/types.go : Node struct 에 csp 이름을 추가합니다.
  * src/core/service/csp.go : CSP의 Ubuntu 18.08 이미지 스펙 아이디를 정의하고 할당될 CIDR 대역을 정의 합니다.
  * src/core/service/mcir.go : CSP 파라메터 검증 로직을 수정합니다.

* 테스트 스크립트
  * docs/test/conf.env : driver 이름 추가합니다.
  * docs/test/batch-register-cloud-info.sh : credential 변수 추가합니다.
  * docs/test/connectioninfo-create.sh : CSP 별 credential 정보를 등록하는 스크립트 추가합니다.

### 소스 코드

#### src/core/app/const.go

* 신규 CSP 상수를 추가합니다.

```
CSP_NHNCLOUD  CSP = "nhncloud"
```

#### src/core/model/types.go
* Node struct 의 `enums` 에 csp 명을 추가합니다.

```
type Node struct {
  Model
  ...
  //Csp   app.CSP  `json:"csp" enums:"aws,gcp,azure,alibaba,tencent,openstack,ibm,cloudit,ncp,ncpvpc"`
  Csp  app.CSP  `json:"csp" enums:"aws,gcp,azure,alibaba,tencent,openstack,ibm,cloudit,ncp,ncpvpc,nhncloud"`
  ...
}
```

#### src/core/service/csp.go

* CSP의 Ubuntu18.04 이미지 아이디 상수를 정의합니다.

```
const (
  ...
  NCP_IMAGE_ID     = "SPSW0LINUX000130"
  ...
)
```

* `getCSPImageId()` 함수에서 CSP의 이미지 아이디를 리턴하도록 수정합니다.

```
if csp == app.CSP_GCP {
  ...
} else if csp == app.CSP_NCP {
  return NCP_IMAGE_ID, nil
} else if  ....
```

* `getCSPCidrBlock()` 함수에서 CSP별로 할당할 CIDR 대역을 중복되지 않도록 정의하고 리턴처리힙니다.

```
switch csp {
 ...
case app.CSP_NCP:
  return fmt.Sprintf("192.168.%d.0/24", 90+rand.Intn(10))
}
```


#### src/core/service/mcir.go

* `CreateIfNotExist()` 함수 CSP 파라메터 검증 로직 수정합니다.

```
//for _, c := range []string{string(app.CSP_AWS), string(app.CSP_GCP), string(app.CSP_AZURE), string(app.CSP_ALIBABA), string(app.CSP_TENCENT), string(app.CSP_OPENSTACK), string(app.CSP_IBM), string(app.CSP_CLOUDIT), string(app.CSP_NCPVPC), string(app.CSP_NCP)}
for _, c := range []string{string(app.CSP_AWS), string(app.CSP_GCP), string(app.CSP_AZURE), string(app.CSP_ALIBABA), string(app.CSP_TENCENT), string(app.CSP_OPENSTACK), string(app.CSP_IBM), string(app.CSP_CLOUDIT), string(app.CSP_NCPVPC), string(app.CSP_NCP), string(app.CSP_NHNCLOUD)}
```

### 테스트 스크립트
​
#### docs/test/conf.env

* driver 환경변수를 정의합니다.

```
export c_NHNCLOUD_DRIVER="nhncloud-driver-v1.0"
```


#### docs/test/batch-register-cloud-info.sh

* CSP credential 환경변수 추가합니다.

``` 
# NHN Cloud
export NHN_IDENTITY_ENDPOINT="https://api-identity.infrastructure.cloud.toast.com"
export NHN_USERNAME="XXX@XXXXX.XXX"
export NHN_PASSWORD="XXXXXX" 
export NHN_TENANT_ID="xxxxxxxxxxxxxxxxxxxxxx"
export NHN_DOMAINNAME="default"
export NHN_REGION="KR1"
export NHN_ZONE="kr-pub-a"
​
./connectioninfo-create.sh NHNCLOUD
```

### docs/test/connectioninfo-create.sh

* CSP 별 credential 정보 등록 로직을 추가합니다. (NHN CLOUD 예제 참조)

```
# NHNCLOUD
if [ "${v_CSP}" == "NHNCLOUD" ]; then
​
    if [ "${v_OPTION}" != "add" ]; then
​
        v_NHNCLOUD_ENDPOINT="${NHN_IDENTITY_ENDPOINT}"
        if [ "${v_NHNCLOUD_ENDPOINT}" == "" ]; then
            read -e -p "Identity Endpoint ? [예:https://api-identity.infrastructure.cloud.toast.com] : "  v_NHNCLOUD_ENDPOINT
            if [ "${v_NHNCLOUD_ENDPOINT}" == "" ]; then echo "[ERROR] missing <nhncloud identity endpoint>"; exit -1;fi
        fi
​
        v_NHNCLOUD_USERNAME="${NHN_USERNAME}"
        if [ "${v_NHNCLOUD_USERNAME}" == "" ]; then
            read -e -p "Username ? [예:mcks] : "  v_NHNCLOUD_USERNAME
            if [ "${v_NHNCLOUD_USERNAME}" == "" ]; then echo "[ERROR] missing <nhncloud username>"; exit -1;fi
        fi
​
        v_NHNCLOUD_PASSWORD="${NHN_PASSWORD}"
        if [ "${v_NHNCLOUD_PASSWORD}" == "" ]; then
            read -e -p "Password ? [예:asdfqwer12] : "  v_NHNCLOUD_PASSWORD
            if [ "${v_NHNCLOUD_PASSWORD}" == "" ]; then echo "[ERROR] missing <nhncloud password>"; exit -1;fi
        fi
​
        v_NHNCLOUD_TENANT_ID="${NHN_TENANT_ID}"
        if [ "${v_NHNCLOUD_TENANT_ID}" == "" ]; then
            read -e -p "Tenant Id ? [예:edfasdfsasdff] : "  v_NHNCLOUD_TENANT_ID
            if [ "${v_NHNCLOUD_TENANT_ID}" == "" ]; then echo "[ERROR] missing <nhncloud tenant id>"; exit -1;fi
        fi
​
        v_NHNCLOUD_DOMAIN="${NHN_DOMAINNAME}"
        if [ "${v_NHNCLOUD_DOMAIN}" == "" ]; then
            read -e -p "Domain Name ? [예:default] : "  v_NHNCLOUD_DOMAIN
            if [ "${v_NHNCLOUD_DOMAIN}" == "" ]; then echo "[ERROR] missing <nhncloud domainname>"; exit -1;fi
        fi
​
    fi
​
    # region
    v_REGION="${NHN_REGION}"
    if [ "${v_REGION}" == "" ]; then
        read -e -p "region ? [예:KR1] : "  v_REGION
        if [ "${v_REGION}" == "" ]; then echo "[ERROR] missing region"; exit -1;fi
    fi
​
    # zone
    v_ZONE="${NHN_ZONE}"
    if [ "${v_ZONE}" == "" ]; then
        read -e -p "zone ? [예:kr-pub-a] : "  v_ZONE
        if [ "${v_ZONE}" == "" ]; then
            if [[ "${v_REGION}" =~ "1" ]]; then
                v_REGION_LOWER="$(echo ${v_REGION} | tr [:upper:] [:lower:] | tr -cd 'a-z')"
            else
                v_REGION_LOWER="$(echo ${v_REGION} | tr [:upper:] [:lower:])"
            fi
        v_ZONE="${v_REGION_LOWER}-pub-a";fi
    fi
fi
```
```
elif [ "${v_CSP}" == "NHNCLOUD" ]; then
echo "- Zone                        is '${v_ZONE}'"
echo "- nhncloud_identity_endpoint 	is '${v_NHNCLOUD_ENDPOINT}'"
echo "- nhncloud_username  			is '${v_NHNCLOUD_USERNAME}'"
echo "- nhncloud_password  			is '${v_NHNCLOUD_PASSWORD}'"
echo "- nhncloud_domainname			is '${v_NHNCLOUD_DOMAIN}'"
echo "- nhncloud_tenantid		 	is '${v_NHNCLOUD_TENANT_ID}'"
  fi
```
```
elif [ "${v_CSP}" == "NHNCLOUD" ]; then
  curl -sX DELETE ${c_URL_SPIDER}/credential/${NM_CREDENTIAL} -H "${c_CT}" -o /dev/null -w "CREDENTIAL.delete():%{http_code}\n"
  curl -sX POST   ${c_URL_SPIDER}/credential                  -H "${c_CT}" -o /dev/null -w "CREDENTIAL.regist():%{http_code}\n" -d @- <<EOF
  {
  "CredentialName":"${NM_CREDENTIAL}",
  "ProviderName":"${v_CSP}",
  "KeyValueInfoList": [
    {"Key":"IdentityEndpoint", "Value":"${v_NHNCLOUD_ENDPOINT}"},
    {"Key":"Username", "Value":"${v_NHNCLOUD_USERNAME}"},
    {"Key":"Password", "Value":"${v_NHNCLOUD_PASSWORD}"},
    {"Key":"DomainName", "Value":"${v_NHNCLOUD_DOMAIN}"},
    {"Key":"TenantId", "Value":"${v_NHNCLOUD_TENANT_ID}"}
  ]
  }
EOF
```
