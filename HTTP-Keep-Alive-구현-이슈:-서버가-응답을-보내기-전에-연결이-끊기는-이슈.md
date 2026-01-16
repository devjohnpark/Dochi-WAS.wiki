## HTTP Keep Alive 구현 이슈 : Socket read error 

Custom WAS에 HTTP Keep Alive을 지원하도록 구현하고 다수의 클라이언트의 Keep-Alive 요청을 테스트 해보기 위하여, 동시 연결을 지원하는 WRK(HTTP benchmarking tool)로 간단한 테스트를 진행하였다.

#### 컴퓨팅 성능

MacBook M1 Pro(16형, 2021년) 기본 모델

- 10코어 CPU(성능 코어 8개 및 효율 코어 2개)
- RAM 16 GB
- 16코어 GPU
- 16코어 Neural Engine
- 200GB/s 메모리 대역폭

#### 웹 서버 기본 환경

* I/O Model: Blocking I/O
* Mininum thread count: 10
* Keep-Alive timeout: 1000ms
* Keep-Alvie max request count: 100
* Socket receive buffer: 408300 byte (408KB)
* Socket send buffer: 146988 byte (146KB)

#### 테스트 환경

로컬 환경(MacBook M1 Pro)에서 실행하므로 네트워크 지연 없음

wrk 실행 명령어: `wrk -t4 -c10 -d30s http://localhost:8080/index.html`

- `-t4` : 4개의 쓰레드 사용
- `-c10` : 10개의 동시 연결 유지
- `-d30s` : 30초 동안 테스트

다음은 제공하는 웹 리소스인 `index.htmnl` 파일이다.
```html
<!DOCTYPE HTML>  
<html lang="en">  
<head>  
    <title>static content</title>  
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />  
</head>  
<body>  
Hello Client!  
<br>  
<img src="image1.png" alt="Example Image 1" />  
<img src="image2.png" alt="Example Image 2" />  
<img src="image3.png" alt="Example Image 3" />  
<img src="image4.png" alt="Example Image 4" />  
<img src="image5.png" alt="Example Image 5" />  
<img src="image6.png" alt="Example Image 6" />  
<img src="image7.png" alt="Example Image 7" />  
<img src="image8.png" alt="Example Image 8" />  
</body>  
</html>
```

`index.html` 파일 요청시, 이미지 파일 8개를 포함하여 다운로드하는 총 용량: **약 228 KB**

* `index.html`: 573Bytes
* `image1.png`: 43KB
* `image2.png`: 15KB
* `image3.png`: 66KB
* `image4.png`: 9KB
* `image5.png`: 23KB
* `image6.png`: 18KB
* `image7.png`: 52KB
* `image8.png`: 1KB

#### 테스트시 컴퓨터 리소스 사용량

* CPU: 기본 7-15% 사용중, 테스트 동안 80-95% 사용 
* RAM: 기본 7-8GB 사용중, 테스트 동안 8-9GB 사용


#### 테스트 결과

**조건**
* Socket receive buffer: 408300 byte
* Keep-Alive, timeout: 1000ms, max request: 100 

```bash
wrk -t4 -c10 -d30s http://localhost:8080/index.html

Running 30s test @ http://localhost:8080/index.html
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.53ms   13.79ms 324.36ms   98.77%
    Req/Sec    12.31k     4.74k   18.64k    66.98%
  1431174 requests in 30.02s, 0.99GB read
  Socket errors: connect 0, read 23848, write 0, timeout 0
Requests/sec:  47673.07
Transfer/sec:     33.87MB
```

**문제: Socket read errror/requests: 약 1.66%**

##### 1. 짧은 지속 연결 시간 때문에 잦은 TCP 연결으로 인한 부하로 socket read error가 발생했나?

**조건**
* Socket receive buffer: 408300 byte
* Keep-Alive, timeout: 20000ms, max request: 100 

```bash
wrk -t4 -c10 -d30s http://localhost:8080/index.html

Running 30s test @ http://localhost:8080/index.html
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     3.08ms   20.01ms 329.60ms   97.49%
    Req/Sec     7.31k     1.99k    9.79k    84.88%
  863827 requests in 30.02s, 615.39MB read
  Socket errors: connect 0, read 8634, write 0, timeout 0
Requests/sec:  28778.04
Transfer/sec:     20.50MB
```

**문제: Socket read errror/requests: 약 1%** 

Keep-Alive Timeout이 1초 였을때보다 20초로 했을때, socket read errror/requests가 0.66% 감소해서 개선되었다. 하지만 부하가 높은 테스트가 아님에도 여전히 socket read errror/requests가 %1가 발생한다.

##### 2. Socket receive buffer의 크기가 작아서 application으로 읽어오는 속도가 느려서 socket read error가 발생했나?

**조건**
* Socket receive buffer: 1024000 byte
* Keep-Alive, timeout: 20000ms, max request: 100 

```bash
wrk -t4 -c10 -d30s http://localhost:8080/index.html

Running 30s test @ http://localhost:8080/index.html
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    17.31ms   71.52ms 657.70ms   94.18%
    Req/Sec     6.12k     2.39k     9.48k    73.29%
  680662 requests in 30.04s, 484.90MB read
  Socket errors: connect 0, read 6802, write 0, timeout 0
Requests/sec:  22655.53
Transfer/sec:     16.14MB
```

**문제: Socket read errror/requests: 약 1%**

Keep-Alive Timeout을 늘려서 개선했을때와 동일하게 socket read errror/requests가 %1가 발생한다.

1초 였을때보다 20초로 했을때, socket read errror/requests가 0.66% 감소해서 개선되었다. 이는 웹서버 성능이 아니라 구현의 근본적인 문제일수 있기 때문에, 부하가 걸리지 않는 환경에서 테스트를 수행해볼필요가 있다고 생각했다.

##### 3. 웹서버 구현에 대한 문제를 찾기 위한 부하가 없는 테스트 결과

스레드 개수와 동시 연결 개수를 1개로 설정하고 1초 동안 요청하는 명령어를 실행시켰다. 그러나 여전히도 **Socket read error**가 요청 개수(requests)의 약 1%를 유지하였다. 즉, 웹서버의 성능 문제가 아니라 궇녀의 문제라는 증거이다.

```bash
wrk -t1 -c1 -d1s http://localhost:8080/index.html

Running 1s test @ http://localhost:8080/index.html
  1 threads and 1 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     3.24ms   11.12ms  80.78ms   93.27%
    Req/Sec     4.54k     3.60k    9.86k    54.55%
  4972 requests in 1.10s, 3.47MB read
  Socket errors: connect 0, read 49, write 0, timeout 0
Requests/sec:   4518.46
Transfer/sec:      3.15MB
```

애플리케이션 단의 로그나 코드에서는 문제점이 잘 안보였기 때문에, HTTP와 TCP 스택에서 문제점을 파악하기 위해서 WireShark로 패킷을 캡쳐하였다. (`/server/resource/.../Webserver performance non overload test with wrk - socket read error`)
![](https://i.imgur.com/1BWlrKE.png)

1. Client -> GET -> Server: 클라에서 서버로부터 FIN, ACK 패킷을 받기전, GET 요청을 함  
2. Server -> FIN, ACK -> Client: 서버에서 클라에게 얘기도 없이 `Socket.close()`를 호출해서 FIN, ACK 패킷 전송  
3. Server -> RST, ASK -> Client: 서버는 GET 요청을 받아서 연결을 강제 종료하였다고 RST, ACK 패킷을 전송 (정상적인 TCP 4-way handshake로 정상 종료한게 아님)  
4. Client -> ASK -> Server: 클라는 FIN, ACK 패킷을 받아서 알겠다고 ACK 패킷을 서버에게 전송  
5. Server -> RST -> Client: 서버에서 ACK 패킷을 받아서 연결을 강제 종료했다고 RST 패킷을 클라에게 전송  
6. Client -> TCP 3 way handshake -> Server: 클라는 서버와 다시 TCP 연결 시도

##### 코드상에서 찾은 문제점 시나리오

결론: 서버에서 `Connection: close`를 명시하지않고 `Socket.close()`한뒤로 클라이언트가 요청을 보내어 socket read error 발생 (위의 HTTP, TCP 패킷을 분석해보면 안다.)

Keep-Alive의 max request 기본값을 100으로 설정하여, 하나의 연결에서 요청 개수가 100개에 도달할때 마다 소켓을 `close()`하였지만, 소켓을 클라이언트에게 닫는다고 명시하지 않아서 발생하였다. 클라이언트는 서버가 소켓을 닫기를 시도한지 모르고 요청을 보내어 서버에서 socket read error가 발생한것이다.