## 사건의 발단

Custom WAS에 HTTP Keep Alive을 지원하도록 구현한 후에 다수의 클라이언트의 Keep-Alive 요청을 테스트를 할려고했다.

처음에는 Apache Bench(ab)를 사용해서 테스트를 해보았지만, 소켓 연결을 유지한채로 여러 요청을 보내는 기능은 제공하지않았다. 그래서 HTTP Persistent Connection 성능 테스트를 지원하는 WRK을 사용하였다.

#### WRK란?

> wrk is a modern HTTP benchmarking tool capable of generating significant load when run on a single multi-core CPU. It combines a multithreaded design with scalable event notification systems such as epoll and kqueue.

WRK는 HTTP benchmarking tool이며, 멀티 스레드로 부하를 생성하고 CPU 코어를 활용한다. 각 스레드는 논블로킹 소켓과 `epoll`(Linux) 또는 `kqueue`(macOS)를 사용하여 비동기 이벤트 기반 방식으로 네트워크 I/O를 처리한다.

성능 부하 테스트 명령어: `wrk -t4 -c10 -d30s http://localhost:8080/` 

- `-t4` : 4개의 쓰레드 사용
- `-c10` : 10개의 동시 연결 유지
- `-d30s` : 30초 동안 테스트

위의 명령어에서 알다시피, wrk가 하나의 스레드로 여러 연결을 동시에 처리할수 있는 이유는 논블로킹과 비동기 이벤트 기반 방식을 사용해서이다.

---
## WRK 성능 테스트에서 클라이언트의 socket read error 발생 

#### 나의 웹 서버 기본 테스트 환경

**로컬 환경에서 웹서버와 WRK를 모두 실행하므로 네트워크 지연 없음**

* I/O Model: Blocking I/O
* Thread count: 10
* Keep-Alive timeout: 1000ms
* Keep-Alvie max request count: 100
* Socket receive buffer: 408300 byte (약 399KB)
* Socket send buffer: 146988 byte (약 144KB)

#### HTTP Persistent Connection 테스트 수행

아래는 WRK 성능 테스트 명령어이다.
```bash
wrk -t4 -c10 -d30s http://localhost:8080/index.html
```

다음은 클라이언트가 요청하는 `index.htmnl` 파일이다.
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

클라이언트는 `index.html` 파일 요청시 이미지 파일 8개를 포함하여 총 9개의 요청을 보내며, 다운로드하는 총 용량은 **약 228 KB**이다. 

* `index.html`: 573Bytes
* `image1.png`: 43KB
* `image2.png`: 15KB
* `image3.png`: 66KB
* `image4.png`: 9KB
* `image5.png`: 23KB
* `image6.png`: 18KB
* `image7.png`: 52KB
* `image8.png`: 1KB

#### HTTP Persistent Connection 테스트 결과

클라이언트인 WRK가 총 1431174개의 요청을 보냈는데, 그중에서 23848개의 소켓 읽기 작업이 에러가 발생했다. (Socket read errror/requests: 약 1.66%)
```bash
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

실행했던 테스트는 소규모 동시 접속 환경에서 부하가 별로 걸리지 않을 것이라고 생각했는데, Socket read errror/requests: 약 1.66%나 나와서 당황했다.  

* Requests/sec: 초당 요청 수
* Transfer/sec: 초당 전송량

---
## 문제 원인 파악

위에서 발생한 웹서버에 부하가 적은 환경에서의 클라이언트 socket read error를 해결하기 위해서, 내가 개발한 웹서버가 무엇이 문제인지 찾아야했다.

#### 1. 짧은 지속 연결 시간 때문에 발생한 문제?

'**짧은 지속 연결 시간 때문에 잦은 TCP 연결으로 인한 부하로 socket read error가 발생한것인지**' 의심이 들었다. 그래서 keep-alive timeout을 기존의 1000ms에서 20000ms로 늘렸다.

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

Keep-Alive Timeout이 1초 였을때보다 20초로 했을때, socket read errror/requests가 0.66% 감소되었다. 하지만 부하가 높은 테스트가 아님에도 여전히 socket read errror/requests가 1%가 발생하였다.

**테스트 결과: Socket read errror/requests 약 1%**

#### 2. Socket receive buffer의 크기가 작았나?

'**Socket receive buffer의 크기에 비해서 application으로 읽어오는 속도가 느려서 socket read error가 발생한것인지**' 의구심이 들었다. 그래서 Socket receive buffer의 크기를 늘려서 테스트를 진행했다. 기존의 약 399KB였던 버퍼의 용량을 1MB로 늘려서 테스트를 수행했다.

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

Keep-Alive timeout을 늘려서 개선했을때와 동일하게 socket read errror/requests가 %1가 발생했다. 이때, 웹서버 성능이 아니라 구현의 근본적인 문제일수 있겠다고 생각했다. 따라서 부하가 거의 없는 환경에서 테스트를 수행해볼필요가 있었다.

**테스트 결과: Socket read errror/requests 약 1%**

#### 3. 웹서버 구현에 대한 문제를 찾기 위한 부하가 없는 테스트 결과

스레드 개수와 동시 연결 개수를 1개로 설정하고 1초 동안 요청하는 명령어를 실행시켰다. 그러나 여전히도 Socket read error가 요청 개수(requests)의 약 1%를 유지하였다. **즉, 웹서버의 성능 문제가 아니라 구현의 문제라는 증거였다.**  **허나 클라이언트의 소겟 읽기 에러이기 때문에 웹서버의 코드에서 문제점을 찾아도 잘 안보였다.**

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

**테스트 결과: Socket read errror/requests 약 1%**

---
## 문제 분석

#### TCP 패킷 캡쳐

애플리케이션 단의 로그나 코드에서는 문제점이 잘 안보였기 때문에, HTTP와 TCP 스택에서 문제점을 파악하기 위해서 WireShark로 패킷을 캡쳐하였다. (`/server/resource/.../Webserver performance non overload test with wrk - socket read error`)
![](https://i.imgur.com/1BWlrKE.png)

**패킷 캡처한것을 보면 RST 패킷이 에러가 발생한 것을 한눈에 알수있다. RST 패킷이 무엇인지 몰랐지만, 패킷의 이름을 통해서도 유추해볼수 있다. RST 패킷은 수신측 애플리케이션이 소켓 연결이 초기화(reset)됬다고 송신측에게 패킷을 전송한것이다. 초기화되었다는 것은 TCP 연결이 성립된 `ESTABLISED` 상태가 초기화된것이다.**

####  시나리오 분석 

위의 시나리오에서는 서버가 클라이언트에게 연결이 초기화 되었다고 패킷을 보낸것이다. 이제 시나리오를 분석해볼수있다.

1. Client -> `GET` -> Server: 클라이언트는 서버로부터 `FIN`패킷을 받기전에 `GET` 요청 전송
2. Server -> `FIN` -> Client: 서버에서 `Socket.close()`를 호출해서 `FIN` 패킷 전송  
3. Server -> `RST` -> Client: 서버는 클라이언트로부터 `GET` 요청을 받아서 연결이 초기화되었다고 `RST` 패킷을 전송 (TCP 4-way handshake로 정상 종료 X)  
4. Client -> `ASK` -> Server: 클라이언트는 서버로부터 `FIN` 패킷을 받아서 알겠다고 `ACK` 패킷을 서버에게 전송  
5. Server -> `RST` -> Client: 서버에서 `ACK` 패킷을 받아서 연결이 초기화 되었다고 `RST` 패킷을 클라이언트에게 전송
6. Client -> TCP 3 way handshake -> Server: 클라이언트는 서버와 다시 TCP 연결 시도

**위의 시나리오에서 `3`번에서 RST 패킷을 서버에서 전송한 시점이 문제가 발생한 결과이다. 그러면 문제는 그 전에 캡처된 패킷에 있을 것이다.** 

**`1`번은 WRK에서 보낸 정상적인 GET 요청이다. 그렇다면 `2`번에서 문제가 발생한것이다. `FIN` 패킷은 소켓을 닫을때 전송된다. 내가 java로 구현한 웹서버에서는 `Socket.close()`를 호출할때 발생한다는 것이다.**

**이는 클라이언트가 서버로부터 정상적인 TCP 연결 끊는 과정을 밟지 않고 서버가 멋대로 소켓을 닫았을 가능성이 높을 것이다.**

---
## 문제 해결

#### 코드로 문제 부분 찾기

**서버에서 클라이언트에게 얘기도 없이 `Socket.close()`를 호출해서 `FIN` 패킷이 전송된것으로 예상되므로**,  웹서버의 소켓을 닫는 로직에 해당하는 코드를 살펴보았다. 그런데 코드를 봐도 문제가 되는 점인 잘 보이지 않았다.

#### 로그로 문제 부분 찾기

다만, 웹서버의 요청 처리 로그를 살펴보니, 각 연결마다 Keep-Alive max 값인 100까지 요청을 처리했다가 새로 연결을 맺고 처리하고있었다.
```bash
[pool-2-thread-5] DEBUG o.d.w.socket.SocketTaskHandler - Running socket task connected to a client [Client: /127.0.0.1, Port: 58431]
[pool-2-thread-5] DEBUG o.d.webserver.socket.SocketWrapper - Start connection timeout: 20000 [Client IP: /127.0.0.1]
[pool-2-thread-9] DEBUG o.d.http.processor.Http11Processor - Processed keep-alive requests count: 100

[pool-2-thread-9] DEBUG o.d.w.socket.SocketTaskHandler - Running socket task connected to a client [Client: /127.0.0.1, Port: 58432]
[pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 58521]
[pool-2-thread-9] DEBUG o.d.webserver.socket.SocketWrapper - Start connection timeout: 20000 [Client IP: /127.0.0.1]
[pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 58522]
[pool-2-thread-1] DEBUG o.d.http.processor.Http11Processor - Processed keep-alive requests count: 100
```

위의 로그는 Keep-Alive의 max request 기본값을 100으로 설정해서 하나의 연결에서 요청 개수가 100개에 도달할때 마다 소켓을 `close()`했다는 의미이다. 

클라이언트(WRK)에서 socket read error가 발생한 확률이 약 1%였다. 여기서 100개 다음 1개의 요청이 에러가 발생을 것이라고 감이 왔다. 그래서 코드에서 keep-alive가 max 값에 도달했을때의 http 응답 메세지와 그 이후 처리 로직을 살펴보았다.

keep-alive가 max 값에 도달했을때의 http 응답 메세지의 헤더를 설정 코드를 보니, `Connection` 헤더의 필드 값이 `close`가 아니라 `keep-alive`로 헤더로 설정되어있었다. 

#### 문제 해결 후 결과 확인

Keep-Alive max 값에 도달했을때, `Connection` 헤더 필드 값을 `close`로 설정하도록 수정하니 해결되었다. 

```bash
wrk -t4 -c10 -d30s http://localhost:8080/index.html

Running 30s test @ http://localhost:8080/index.html
  4 threads and 10 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.14ms   11.02ms 243.60ms   98.84%
    Req/Sec    15.73k     3.75k   19.27k    89.26%
  1866650 requests in 30.01s, 1.30GB read
Requests/sec:  62193.97
Transfer/sec:     44.28MB
```

위의 테스트 결과처럼, 이후로는 웹서버에 과부하를 주진 않는다면 더 이상 socket read error가 발생하지 않았다.  서버는 소켓을 닫는다고 명시하지 않고 응답 메세지를 보내고, 클라이언트는 서버가 소켓을 닫기를 시도한지 모르고 요청을 보냈기 때문에, 클라이언트(WRK)에서 socket read error가 발생한것이였다. 

**코드보단 로그로 문제 지점을 찾는 것이 더 빠른 경로라고 체감할수 있었다.**
