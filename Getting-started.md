### Preparation

* Golang 1.16.+ ([Download and install](https://golang.org/doc/install))

### Dependencies

* CB-Tumblebug [v0.4.0](https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.4.0)
* CB-Spider [v0.4.0](https://github.com/cloud-barista/cb-spider/releases/tag/v0.4.0)


### Clone

```
$ git clone https://github.com/cloud-barista/cb-mcks.git
$ cd cb-mcks
$ go get -v all
```

### Run 

```
$ export CBLOG_ROOT="$(pwd)"
$ export CBSTORE_ROOT="$(pwd)"
$ go run src/main.go
```

### Build and Execute

```
$ go build -o cb-mcks src/main.go
```

```
$ export CBLOG_ROOT="$(pwd)"
$ export CBSTORE_ROOT="$(pwd)"
$ nohup ./cb-mcks & > /dev/null
```

### Verify

```
$ curl -s  http://localhost:8080/mcks/healthy -o /dev/null -w "code:%{http_code}"

code:200
```
