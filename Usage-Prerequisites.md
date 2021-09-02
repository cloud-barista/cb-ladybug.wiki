## Cloud Connection Info.

* MCKS를 활용하기 위해서는 "Cloud Connection Info." 가 등록되어 있어야 한다.
* "Cloud Connection Info." 은 ***Cloud Driver***, ***Credential***, ***Region*** 정보가 필요

## Get "Cloud Connection Info." list

```
$ curl -sX GET -H "Content-Type: application/json" http://localhost:1024/spider/connectionconfig
```


## Create a "Cloud Connection Info."

### Create a cloud-driver

* **AWS**
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/driver -d @- <<EOF
{
  "DriverName"        : "<Cloud Driver Name>",
  "ProviderName"      : "AWS",
  "DriverLibFileName" : "aws-driver-v1.0.so"
}
EOF
```

* **GCP**
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/driver -d @- <<EOF
{
  "DriverName"        : "<Cloud Driver Name>",
  "ProviderName"      : "GCP",
  "DriverLibFileName" : "gcp-driver-v1.0.so"
}
EOF
```

* **Azure**
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/driver -d @- <<EOF
{
  "DriverName"        : "<Cloud Driver Name>",
  "ProviderName"      : "AZURE",
  "DriverLibFileName" : "azure-driver-v1.0.so"
}
EOF
```

* **Alibaba**
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/driver -d @- <<EOF
{
  "DriverName"        : "<Cloud Driver Name>",
  "ProviderName"      : "ALIBABA",
  "DriverLibFileName" : "alibaba-driver-v1.0.so"
}
EOF
```

### Create a credential

* **AWS**  _([more information](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/credential -d @- <<EOF
{
  "CredentialName"   : "<Credential Name>",
  "ProviderName"     : "AWS",
  "KeyValueInfoList" : [
    {"Key" : "ClientId",       "Value" : "<aws_secret_access_key>"},
    {"Key" : "ClientSecret",   "Value" : "<aws_access_key_id>"}
  ]
}
EOF
```

* **GCP** _([more information](https://cloud.google.com/iam/docs/creating-managing-service-account-keys))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/credential -d @- <<EOF
{
  "CredentialName"   : "<Credential Name>",
  "ProviderName"     : "GCP",
  "KeyValueInfoList" : [
    {"Key" : "ProjectID",   "Value" : "<project_id>"},
    {"Key" : "ClientEmail", "Value" : "<client_email>"},
    {"Key" : "PrivateKey",  "Value" : "<private_key>"}
  ]
}
EOF
```

* **Azure** _([more information](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/credential -d @- <<EOF
{
  "CredentialName"   : "<Credential Name>",
  "ProviderName"     : "AZURE",
  "KeyValueInfoList" : [
    {"Key" : "ClientId",        "Value" : "<clientId>"},
    {"Key" : "ClientSecret",    "Value" : "<clientSecret>"},
    {"Key" : "TenantId",        "Value" : "<tenantId>"},
    {"Key" : "SubscriptionId",  "Value" : "<subscriptionId>"}
  ]
}
EOF
```

* **Alibaba** _([more information](https://www.alibabacloud.com/help/doc-detail/53045.htm))_

```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/credential -d @- <<EOF
{
  "CredentialName"   : "<Credential Name>",
  "ProviderName"     : "ALIBABA",
  "KeyValueInfoList" : [
    {"Key" : "ClientId",       "Value" : "<AccessKey ID>"},
    {"Key" : "ClientSecret",   "Value" : "<AccessKey secret>"}
  ]
}
EOF
```

### Create a region

* **AWS**  _([more information](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/region -d @- <<EOF
{
  "RegionName"       : "<Region Name>",
  "ProviderName"     : "AWS", 
  "KeyValueInfoList" : [
    {"Key" : "Region", "Value" : "<region>"},
    {"Key" : "ResourceGroup", "Value" : "<resource group>"}
  ]
}
EOF
```

* **GCP**  _([more information](https://cloud.google.com/compute/docs/regions-zones))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/region -d @- <<EOF
{
  "RegionName"       : "<Region Name>",
  "ProviderName"     : "GCP", 
  "KeyValueInfoList" : [
    {"Key" : "Region", "Value" : "<region>"},
    {"Key" : "Zone",   "Value" : "<zone>"}
  ]
}
EOF
```

* **Azure**  _([more information](https://docs.microsoft.com/en-us/azure/availability-zones/az-region))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/region -d @- <<EOF
{
  "RegionName"       : "<Region Name>",
  "ProviderName"     : "AZURE", 
  "KeyValueInfoList" : [
    {"Key" : "Region", "Value" : "<region>"},
    {"Key" : "Zone",   "Value" : "<zone>"}
  ]
}
EOF
```

* **Alibaba**  _([more information](https://www.alibabacloud.com/help/doc-detail/89155.htm))_
```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/region -d @- <<EOF
{
  "RegionName"       : "<Region Name>",
  "ProviderName"     : "ALIBABA", 
  "KeyValueInfoList" : [
    {"Key" : "Region", "Value" : "<region>"},
    {"Key" : "Zone",   "Value" : "<zone>"}
  ]
}
EOF
```

### Create a connection info. 

```
$ curl -sX POST  -H "Content-Type: application/json" http://localhost:1024/spider/connectionconfig -d @- <<EOF
{
	"ConfigName"     : "<Connection Info. Name>",
	"ProviderName"   : "<CSP>", 
	"DriverName"     : "<Cloud Driver Name>", 
	"CredentialName" : "<Credential Name>", 
	"RegionName"     : "<Region Name>"
}
EOF
```
