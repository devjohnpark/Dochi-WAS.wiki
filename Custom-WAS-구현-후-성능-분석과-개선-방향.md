## Custom WAS과 Tomcat 부하 테스트 결과 및 비교

#### Custom WAS

* **통계**
	![](https://i.imgur.com/1fh6ntl.png)

* **시간에 따른 응답 시간 백분위**
	![](https://i.imgur.com/zeMWfsw.png)

* **시간에 따른 RPS** 
	![](https://i.imgur.com/kxGQwMM.png)


#### Tomcat

* **통계**	
	![](https://i.imgur.com/g24UpUy.png)

* **시간에 따른 응답 시간 백분위**
	![](https://i.imgur.com/7oqJYeD.png)

* **시간에 따른 RPS** 
	![](https://i.imgur.com/pBPxYa1.png)


#### Custom WAS와 Tomcat의 주요 항목 통계 비교

| 항목                             | Custom WAS |  Tomcat | Tomcat 대비 Custom WAS 성능 |
| ------------------------------ | ---------: | ------: | ----------------------- |
| **RPS(Throughput)**            |    6427.54 | 5096.36 | **약 1.26배 빠름**          |
| **Errors (%)**                 |      0.00% |   0.00% | **동일**                  |
| **95th pct (ms)**              |   32940.05 |  598.00 | **약 55.08배 느림**         |
| **99th pct (ms)**              |   43806.93 | 1094.84 | **약 40.02배 느림**         |
| **Response Time Average (ms)** |     350.58 |  441.28 | **약 1.26배 빠름**          |

---
## Custom WAS 성능 평가와 분석

위의 비교 결과를 보면, **Tomcat은 부하 테스트 임계치 조건 중 `P95 <= 1000ms`을 만족했지만 Custom WAS를 이를 만족하지 못했다.** 

#### 응답 시간 백분위 결과 원인

RPS는 tomcat보다 1.26배 높았으나 그에 비해 p95, p99가 터무늬 없이 낮았다. 그에 대한 원인을 살펴보기 위해서 Jmeter 리포트의 시간 당 응답 시간 백분위 그래프를 살펴보았다.
![](https://i.imgur.com/zr7tHNB.png)

**P95의 지표가 테스트 종료 시점에서 껑충 뛴것을 알수있다.** 그래서 Custom WAS의 요청 처리 마지막 시간대의 로그를 찾아봤다. 확인 결과, 2975개의 요청 작업은 큐에서 대기하다가 연결 종료만을 수행하였다. **3000명 동접자 환경에서 Custom WAS의 스레드 풀 크기인 25개를 제외하고 나머지 작업은 큐에서 지연됬던 것이다.** 

Custom WAS는 keep-alive를 지원하므로 연결당 keep-alive max값인 100개의 요청을 처리하여 응답시간이빨라 P95는 0에 가까웠다. 헌데 **테스트 종료시점에는 스레드 25개로 2975개의 각 소켓별로 1개의 연결 종료 요청만을 처리**하게된다. 그로 인해 응답 시간이 느려져 P95가 약 30000ms로 튄것을 알수있다.

**P99는 일정 주기로 튀고 있는것을 알수있다.** P99가 N분 단위로 약 10000 ~ 50000ms 까지 폭등했다가 이 구간이 지나면 다시 약 0 ~ 100ms으로 급감한다. 이것은 **단발성 장애**가 아니라 **구조적인 병목**이 **주기적으로 반복**된다는 것을 뜻한다. **즉, 작업이 큐에 주기적으로 밀렸다가 한꺼번에 비워지도록 동작**하는것이다.

#### 구조적 병목 원인 

**Custom WAS는 Blocking I/O 기반이어서 각 워커 스레드는 소켓을 점유하게된다.** 따라서   `java.net.Socket$Soc ketInputStream.read()`는 요청 데이터가 들어올 때까지 스레드는 블로킹된다. 그래서 아래와 같이 **스레드 풀의 병목 현상**이 일어 날수 있다.

1. 모든 스레드가 동시에 블로킹 되는 순간이 발생
2. 스레드 풀이 일시적으로 멈춤
3. 그 시간 동안 큐에 요청 작업이 계속 쌓여서 p99 급증
4. 스레드가 깨어나면 한꺼번에 처리하여 p99 급락

또한 Blocking I/O 기반 WAS에서 **지속 연결(Keep-Alive)의 병목**도 발생될것도 생각하게되었다. WAS의 로그를 확인해보니 부하테스트에서는 keep-alive timout 초과 전에 모두 `read()`가 호출되어서 결과에는 영향을 미치지 않았다. 

1. 하나의 연결에 대해 여러 요청을 처리하므로 스레드가 소켓을 오래 잡고 있음
2. 그동안 새로운 요청이 큐에 쌓여서 P99 증가
3. `read()`가 호출되고 나서 최대 Keep-Alive Timout 동안 Blocking 됨

---
## Custom WAS 성능 개선 방향

위에서 성능 평가 후 분석 결과, 동접자가 많을시 **응답 지연 시간의 주기적인 급증급감 패턴** 발견되었다. 이를 근복적으로 해결하기위해서 Blocking I/O 에서 Non-Blocking I/O 기반으로 리팩토링 할수있다. 

그전에 먼저 기존의 **Blocking I/O 모델**에서 성능과 확장성을 개선할 방법을 찾을려고했다.
1. 큐에서 대기하는 요청 작업을 줄여야하므로 스레드 수의 개수를 늘려보면서 적절한 스레드 풀 개수를 찾는다.
2. 요청 처리 로직에서 병목이 지점을 발견하면 처리 속도를 높여서 응답 지연시간도 줄여본다.
3. 기존 Blocking I/O의 구조적 병목을 해결하기 위해 향후 Non-Blocking I/O을 지원하도록 확장성 갖춘다.

#### 1. Thread Pool 크기 변경에 따른 성능 비교와 적절한 스레드 수 찾기

**목표**: 스레드 수를 점진적으로 늘려가면서 응답 지연 시간 백분위를 줄여본다.

Blocking I/O 기반 WAS에서 Keep-Alive를 지원할 때, 실제 요청을 처리할 수 있는 스레드 수보다 더 많은 연결(소켓)이 유지되면, 스레드가 할당되지 못한 연결은 요청 처리가 지연되거나 keep-alive timeout까지 대기하게 된다.

그러므로 **keep-alive timeout을 짧게 유지**하고 **실행가능한 스레드 수는 동시 요청 수를 수용할 수 있을 만큼 확보**하는 것이 좋다. 그러나 스레드 수가 CPU 코어 대비 지나치게 많으면 컨텍스트 스위칭 오버헤드 증가로 성능이 저하될 수 있다. 그러므로 **CPU 코어 대비 적절한 스레드 풀 크기 설정**이 필요하다.

해당 부하 테스트는 **vCPU 1개 에서 실행**되고 **대부분 네트워크 I/O bound** 작업이기 때문에 스레드 풀의 크기를 25개로 잡았었다. 헌데 테스트 결과를 보니 스레드풀 크기를 점진적으로 늘려가면서 테스트해보는 것이 좋다고 판단했다.

##### 1. 스레드 풀 크기 점진적 증가

기존의 스레드 풀의 크기는 25개 였으므로 100 -> 250 -> 500 -> 1000로 늘려가면서 테스트를 수행하였다. 
이중에서 스레드 수가 500개 일때 성능이 가장 좋아졌고 더 늘렸을 경우에 성능이 저하되었다.
![](https://i.imgur.com/7HhJn6P.png)


| 항목                             | Custom WAS 스레드 풀 크기 25 | Custom WAS 스레드 풀 크기 500 | 스레드 풀 크기 25 대비 500 성능 비교 |
| ------------------------------ | ---------------------: | ----------------------: | ------------------------ |
| **RPS(Throughput)**            |                6427.54 |                 7072.56 | **약 1.10배 향상**           |
| **Errors (%)**                 |                  0.00% |                   0.00% | **동일**                   |
| **95th pct (ms)**              |               32940.05 |                23595.80 | **약 1.40배 개선**           |
| **99th pct (ms)**              |               43806.93 |                33223.97 | **약 1.32배 개선**           |
| **Response Time Average (ms)** |                 350.58 |                  370.93 | **약 1.06배 악화**           |

##### 2. 스레드 풀 크기 == 동접자 수 

**스레드 풀 크기와 동접자 수를 동일**하게 하면, 요청 작업의 대기 시간이 비교적 고르게 분포할거라 생각했다. 그래서 스레드 풀 크기와 동접자 수를 동일하게 해서 테스트해보고 싶었지만, EC2의 t2.micro는 3000개 스레드 생성시에 스택 메모리 용량이 부족했다. 따라서 아쉬운대로 스레드 풀의 크기를 2000개로 테스트 해봤다.

다음은 **Custom WAS의 시간 당 응답 시간 백분위 그래프**를 보면, 스레드가 25개 일때에 비해서 기울기가 안정성을 띈다.
![](https://i.imgur.com/AkkoRmz.png)

아래는 **Tomcat의 시간 당 응답 시간 백분위 그래프**이다. 위의 그래프는 아래와 같이 기울기가 튀지않고 비슷한 형태를 띄는것을 알수있다. 
![](https://i.imgur.com/7oqJYeD.png)

이전의 동접자 3000명 대비 스레드가 25개 일때는 작업이 큐에 주기적으로 밀렸다가 한꺼번에 비워지도록 동작했었다. 이번에 스레드 수를 동접자 수에 가깝게 맞추니, **큐에 대기하는 작업이 줄어들어서 비교적 응답 시간이 고르게 처리**된것을 알수있다.

하지만 스레드 풀의 크기가 500일때보다 성능이 저하되었다. 테스트 환경인 **단일 코어 대비 과도한 스레드 수로 인해 아래의 비용이 발생**하기 때문에 RPS가 아주 약간 개선된것에 비해 응답 지연 시간(P95, P99)은 더 늘어났다.**
* 스케줄링(Scheduling): 어떤 스레드를 언제 CPU 코어에 올릴지 결정
* 경합(Contention): 여러 스레드가 같은 CPU 코어를 동시에 요구하는 상태
* 컨텍스트 스위칭(Context Switching): 실행 중인 스레드를 멈추고 다른 스레드로 교체
![](https://i.imgur.com/ift6L8y.png)

| 항목                             | Custom WAS 스레드 풀 크기 2000 | Custom WAS 스레드 풀 크기 500 | 스레드 풀 크기 500 대비 2000 성능 비교 |
| ------------------------------ | ------------------------ | ----------------------- | -------------------------- |
| **RPS(Throughput)**            | 8314.08                  | 7072.56                 | **약 1.18배 향상**             |
| **Errors (%)**                 | 0.00%                    | 0.00%                   | **동일**                     |
| **95th pct (ms)**              | 31868.90 ms              | 23595.80                | **약 1.35배 느림**             |
| **99th pct (ms)**              | 44186.98 ms              | 33223.97                | **약 1.33배 느림**             |
| **Response Time Average (ms)** | 314.90 ms                | 370.93                  | **약 1.18배 개선**             |

#### 2. 요청 처리 로직에서 병목 지점을 찾아 개선 후 성능 비교

**목표**: 요청 처리 속도를 높여서 응답 지연 시간 백분위(p95, p99)도 줄여본다.

요청 처리 로직에서 병목이 발생할수 있으니, 병목 지점을 분석해서 발견하면 개선이 필요하다. 다음은 요청 처리 로직에서 병목 지점을 분석하고 해결하여 성능 비교를 하는 상세 과정이다.
1. [[Custom WAS 요청 처리 로직에서 병목 지점 분석]]
2. [[Custom WAS 요청 처리 병목 개선을 위한 해결]]
3. [[Custom WAS 요청 처리 병목 개선 전후 성능 비교]]


##### 1. 병목 지점 분석 과정

1. Custom WAS의 요청 처리 로직에서 병목 현상 발생
2. 쉽게 관측 가능한 GC 사용량 모니터링 수행
3. jstat으로 요청당 GC 측정과 비용 계산
4. Heap Dump 분석으로 Young GC 유발 객체 확인
5. 코드 레벨에서 Young GC 유발하는 객체의 생성 로직 파악
6. 요청 헤더 파싱 방식의 문제 발견 후 비용 파악
7. 문제 로직의 CPU 실행시간을 측정해서 병목 비용 계산
8. 문제 로직이 총 CPU 실행시간의 약 47%를 차지하여 병목 지점 확정

##### 2. 병목 지점의 해결책

1. 요청 헤더 파싱 속도를 높이기 위해서 문자열 기반 파싱이 아니라 **바이트 단위 파싱**이 필요
2. Young GC 폭증을 줄이기 위해 파싱된 모든 헤더 요소를 디코딩해서 문자열 객체로 저장하지않고 **실제 헤더 요소 접근시에 디코딩**이 필요

##### 3. 해결책을 위한 구현 전략

1. 헤더 전체의 입력 버퍼링과 바이트 단위로 파싱
2. 파싱한 헤더 요소를 인덱스 구간으로 저장해놓고 헤더 요소 접근 시점에 디코딩


##### 4. 해결책을 위한 설계와 구현

1. 입력 버퍼링과 바이트 단위 파싱을 위한 객체간의 협력 설계와 구현
2. 헤더 전체 버퍼링에 따른 입력 버퍼링 최대 효율 뽑아내기
3. 헤더 요소 접근 시점에 디코딩을 하기 위한 설계와 구현

##### 5. 요청 처리 로직 개선 전후 성능 비교

| 항목                             | Custom WAS 성능 개선 전 | Custom WAS 성능 개선 후 | Custom WAS 성능 개선 전후 비교 |
| ------------------------------ | -----------------: | -----------------: | ---------------------- |
| **RPS(Throughput)**            |            6427.54 |           11639.38 | **약 1.81배 개선**         |
| **Errors (%)**                 |              0.00% |              0.00% | **동일**                 |
| **95th pct (ms)**              |           32940.05 |           17919.00 | **약 1.84배 개선**         |
| **99th pct (ms)**              |           43806.93 |           23817.99 | **약 1.84배 개선**         |
| **Response Time Average (ms)** |             350.58 |             225.51 | **약 1.55배 개선**         |
#### 3. Non-blocking I/O 확장 

**목표**: 향후 Non-Blokcing I/O 지원을 위해서 소켓을 추상화한다.

Non-Blocking I/O 기반 WAS는 소켓에 읽을 데이터가 준비되면 이벤트 감지 Poller Thread가 이를 감지하고 Worker Thread에게 작업을 할당한다. 이렇게 워커 스레드는 소켓을 점유하지 않기 때문에 요청이 올때까지 스레드 낭비가 발생하지 않는다. 그러므로 큐 적체 현상은 Blocking I/O보다 훨씬 적다. 따라서 향후 Non-Blocking을 지원하도록 소켓을 추상화해서 확장성을 확보한다.

```java
public abstract class SocketWrapper<E> {  
    private static final Logger log = LoggerFactory.getLogger(SocketWrapper.class);  
    protected final E socket;  
    private final SocketConfig config;  
    private int keepAliveCount = 0;  
  
    protected SocketWrapper(E socket, SocketConfig config) {  
        this.socket = socket;  
        this.config = config;  
    }  
  
    public abstract int read(byte[] buffer, int off, int len) throws IOException;  
  
    public abstract void write(byte[] buffer, int off, int len) throws IOException;  
  
    public abstract void close() throws IOException;  
  
    public abstract void flush() throws IOException;  
  
    public abstract boolean isConnected();  
  
    public abstract boolean isClosed();  
  
    public abstract void setConnectionTimeout(int connectionTimeout) throws IOException;  
  
    public abstract void setReceiveBufferSize(int receiveBufferSize) throws IOException;  
    public abstract void setSendBufferSize(int sendBufferSize) throws IOException;  
  
    public int incrementKeepAliveCount() { return ++keepAliveCount; }  
  
    public int getKeepAliveCount() { return keepAliveCount; }  
  
    public int getConfigKeepAliveTimeout() { return config.getKeepAliveTimeout(); }  
  
    public int getConfigMaxKeepAliveRequests() { return config.getMaxKeepAliveRequests(); }  
  
    public int getConfigConnectionTimeout() { return config.getConnectionTimeout(); }  
}
```
