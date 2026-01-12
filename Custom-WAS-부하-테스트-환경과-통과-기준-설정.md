## 직접 구현한 Custom WAS 부하 테스트 개요
#### Custom WAS 부하 테스트 개요

WAS(Web Application Server)는 기본적으로 HTTP 요청을 수신하고 응답을 전송하는 웹서버의 역할을 수행합니다. 그러므로 WAS를 직접 구현한 후에는 HTTP 웹서버로서의 처리 성능을 측정할 필요가있다.

이를위해 정적 리소스의 GET 요청 기반으로 부하 테스트를 수행해서 다음과 같은 핵심 기능에 대한 성능을 분석하고자했다.

- HTTP 요청 메시지 파싱 속도
- 소켓 I/O 처리 성능
- 초당 처리 가능한 동시 연결 수

정적파일에 대한 GET 요청으로 테스트는 요청 처리 로직의 복잡도를 최소화할수있습니다. (정적 파일은 메모리에 캐싱되어서 이후 요청부터는 디스크에서 애플리케이션으로의 입력은 발생하지않습니다.)

그리고 순수한 서버 프로그램의 처리 성능의 측정을 위하여, 동일 하드웨어 서버에 가상 서버 인스턴스 간(클라이언트와 서버)에 통신을 해서 네트워크 통신 변수를 제거하였습니다.

#### 부하테스트 시나리오 (수정 혹은 삭제 필요)

1. 동일 머신의 가상 머신에 클라이언트(Jmeter)와 서버(Custom WAS) 프로그램 실행
2. 클라인트에서 서버의 Private IP로 GET 요청 전송
3. 서버에서 GET 요청에 대해 정적 리소스 HTML 파일을 응답
4. P95, RPS, Socket I/O (네트워크 수신/전송량), Erros 위주로 성능 파악과 Tomcat과 비교


---
## 부하 테스트 환경

**직접 구현한 WAS의 내부 처리 성능**을 측정해보고싶었습니다. 이를 위해, 아래의 부하 테스트 환경으로 설정하였습니다.

* **기본적인 I/O 성능 측정**을 위해 요청과 응답 메세지를 500B ~ 1KB 용량으로 지정
* **요청 처리 로직의 최소화**를 위해 GET 요청에 대한 정적 리소스 응답 (이후 정적 리소스는 메모리에 캐싱되어 이후 요청부터 파일 입력 미발생)
* **네트워크 통신 변수 제거**를 위해 동일한 머신에서 2개의 가상 머신을 띄워서 클라이언트와 서버간에 통신 수행

#### 전체 테스트 환경 설정

| 항목                     | 내용                                                 |
| ---------------------- | -------------------------------------------------- |
| **테스트 도구**             | Apache JMeter 5.6.3                                |
| **프로토콜**               | HTTP/1.1 (Keep-Alive)                              |
| **서버 환경(WAS)**         | AWS EC2 (t2.micro, 1 vCPU, 1 GB RAM, Ubuntu 22.04) |
| **클라이언트 환경(Jmeter)**   | AWS EC2 (t3.small, 2 vCPU, 2 GB RAM, Ubuntu 22.04) |
| **클라이언트 스레드 수(동접자 수)** | 3000개(명)                                           |
| Rarm-up 시간             | 5분 (5분에 걸쳐서 동접자 3000명 도달)                          |
| **총 테스트 시간**           | 20분 (0-5분: 점진적 부하 테스트, 5-20분: 부하 지속 안정성 테스트)       |
| HTTP 요청                | GET /index.html                                    |
| HTTP 응답                | index.html (530 bytes )                            |

#### 공통 WAS 내부 환경 설정

| 항목                                                                  | 값     |
| ------------------------------------------------------------------- | ----- |
| Accept count (backlog size)                                         | 100   |
| Keep-Alive max requests (maximum number of requests per connection) | 100   |
| Connection timeout (keep-alive timeout)                             | 20s   |
| Thread pool size (number of threads)                                | 25    |
| Web resource caching                                                | false |

#### HTTP 요청과 응답 설정

**HTTP 요청의 실제 환경과 맞추기 위해**, 크롬 브라우저에서 보내는 아래의 헤더로 GET 요청에 대한 정적 리소스를 응답을 반복하는 테스트를 수행하였습니다.
```bash
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,_/_;q=0.8,application/signed-exchange;v=b3;q=0.7  
Accept-Encoding: gzip, deflate, br, zstd  
Accept-Language: en-US,en;q=0.9,ko;q=0.8  
Connection: keep-alive  
Cookie: Idea-4a91a283=4d2152c0-f6eb-498f-a7ac-9ebbf2816f9c  
Host: 172.31.35.97:8080  
Sec-ch-ua: "Chromium";v="142", "Google Chrome";v="142", "Not_A Brand";v="99"  
Sec-ch-ua-mobile: ?0  
Sec-ch-ua-platform: "macOS"  
Sec-fetch-dest: document  
Sec-fetch-mode: navigate  
Sec-fetch-site: none  
Sec-fetch-user: ?1  
Upgrade-insecure-requests: 1  
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36
```

**Socket I/O 처리량을 측정하기 위해**, 아래와 같이 요청과 응답 메세지의 용량을 700 ~ 750 bytes로 맞췄습니다. 530 bytes의 html 파일을 응답하는 테스트를 수행하였습니다. 

* 요청 메세지 총 용량: 735 bytes
	* Header: 737 bytes
	* Empy Line: 2 bytes
* 응답 메세지 총 용량: 706 bytes
	* Header: 174 bytes 
	* Empy Line: 2 bytes
	* Body: 530 bytes (정적 html 파일)

#### 부하 테스트 임계치 설정

* P95 <= 1000ms: 전체에서 하위 95% 요청이 응답시간 0.5초이하
* Error Rate <= 0.1%: 전체에서 요청 실패율 0.1% 이하

평균 응답 시간(Response Time Average)은 지연전까지의 빠른 응답 시간으로 평균값의 일관성이 왜곡될수 있다. 그러므로 응답 시간 백분위로 꼬리 지연(Tail latency)를 알수있다. 나는 P95 지표를 임계치로 설정하였다.

