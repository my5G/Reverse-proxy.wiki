## Requirements

Install Go (assuming there is no previous version installed):
```bash
$ wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
$ sudo tar -C /usr/local -zxvf go1.14.4.linux-amd64.tar.gz
$ mkdir -p ~/go/{bin,pkg,src}
$ echo 'export GOPATH=$HOME/go' >> ~/.bashrc
$ echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
$ echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
$ source ~/.bashrc
```

## my5G Reverse-proxy installation

1- Download the source code:
```bash
$ git clone https://github.com/my5G/Reverse-proxy.git
```

2- Install the dependencies:
```bash
$ cd Reverse-proxy
$ go mod download
```
  
3- Build the binary:
```bash
$ cd cmd 
$ go build app.go
```

4- Edit [configuration](https://github.com/my5G/Reverse-proxy/blob/main/config/config.yaml) file and make the following procedures.


1. Configure **http** with the HTTP IP address and its port. You will need to use HTTP server and its API REST for configuration of AMFs. For example:
```yaml
http:
  ip: "127.0.0.1"
  port: 8080
```

2. Configure **sctp** with the Reverse Proxy IP address and its port. You will need to use these information to connect with your GNB/N3IWF. For example:
```yaml
sctp:
  ip: "127.0.0.1"
  port: 9488
```

3. Use the API REST of Reverse proxy to setting the AMFs for load balacing of SCTP connections:
 * For more information about see the [usage page](https://github.com/my5G/Reverse-proxy/wiki/Usage).

```
curl --location --request POST 'http://127.0.0.1:8080/api/v1/amf' --header 'Content-Type: application/json' --data-raw '{
    "name": "amf1",
    "ip": "127.0.0.1",
    "port": 38412,
    "state": 1
}'

curl --location --request POST 'http://127.0.0.1:8080/api/v1/amf' --header 'Content-Type: application/json' --data-raw '{
    "name": "amf2",
    "ip": "127.0.0.1",
    "port": 38413,
    "state": 1
}'
```

5- Representing Topology:

<img width="80%" src="https://github.com/my5G/Reverse-proxy/blob/main/docs/media/img/usecase.png" alt="architecture"/>

Done! The software is successfully installed.