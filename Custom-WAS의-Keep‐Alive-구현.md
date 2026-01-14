## 1. 문제 발생 시나리오

이제까지 내가 구현한 초기 웹서버 모델은 하나의 TCP 연결에 대해서 하나의 요청을 처리하는 구조이다.
![](https://i.imgur.com/ey8zXOl.png)

일단 나는 WAS의 초기 모델을 구현했을때, HTTP Keep-Alive에 대해서는 이론적으로만 어느정도 알고 있었다. 실제로는 어떻게 동작하는지는 몰랐었다.

내가 개발한 WAS를 크롬 브라우저로 테스트하기위해서 `index.html`파일을 `GET` 요청해보았다. 해당 `index.html`파일은 8개의 이미지 페이지 로딩이 필요했다. 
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

#### 2. 서버의 요청 처리 결과

크롬 브라우저로 요청을 날려보니, WAS에게 요청하기 위해서 병렬로 최대 6개의 연결을 맺는것을 로그로 확인하였다. 

아래는 클라이언트와 연결된 소켓 6개에 대한 로그이다. 로컬 환경에서 요청했으므로 모든 소켓의 IP는 `127.0.0.1`이고 포트 번호만 다른것을 알수 있다.
```bash
2025-03-14 17:15:55.408 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55111]
2025-03-14 17:15:55.427 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55112]
2025-03-14 17:15:55.543 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55116]
2025-03-14 17:15:55.545 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55117]
2025-03-14 17:15:55.546 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55119]
2025-03-14 17:15:55.546 [pool-1-thread-1] INFO  o.dochi.webserver.socket.Connector - Accepted new client connection [Client IP: /127.0.0.1, Port: 55120]
```

#### 3. 클라이언트의 요청 결과

이때는 HTML 태그에 대해서 잘 알지 못했기 때문에 브라우저가 `index.html`요청에 의해서 여러개의 요청을 전송한다고 생각하지 못했다. 개발자 도구로 확인해보니 브라우저가 이미지에 대해서 개별적인 HTTP 요청을 보낸것을 알았다.

클라이언트는 `index.html` 파일 요청시 이미지 파일 8개를 포함하여 총 9개의 요청을 보내며, 다운로드하는 총 용량은 **약 228 KB**이다. 
![](https://i.imgur.com/UaMnE86.png)

즉, 브라우저가 HTML 파싱 중 `<img src="...">` 태그로 확인하고 각 `src` 속성에 대해 개별적인 연결시도 후 요청을 한것이다.

이처럼 **HTML 안에 외부 리소스(이미지, CSS, JS 등)가 있으면, 각 리소스마다 별도 요청이 발생**하는 것을 깨달
았다. 이는 **하나의 요청**에 대해 필요한 리소스를 제공받기위해 **여러 TCP 소켓 연결을 맺는다는 것**이다.

---
## 2. 문제의 비용

#### 1. 값비싼 TCP 연결과 해제 비용

클라이언트와 서버 애플리케이션간의 통신을 위해서는 TCP 연결이 필요하고, 요청이 처리된 이후에는 연결 리소스 제거를 위해서 연결 해제가 필요하다.

**문제는 내가 구현한 웹서버는 하나의 연결에 대해서 하나의 요청만을 처리하기 때문에 이는 매 요청마다 TCP 3와 4 Way Handshake 비용 발생시킨다.** 이 작업은 물리적으로 멀리 떨어진 클라이언트와 서버간에 네트워크 통신이 3 + 4번이나 필요하기 때문이다. 이로 인해 매번 요청마다 TCP 3와 4 way handshake을 해야되서 요청 처리 시간이 늘어난다. 
![](https://i.imgur.com/e2ItWWL.png)

#### 2. 커널 자원 낭비

매 요청마다 소켓을 생성하게 되면 OS 래벨의 자원도 낭비하게 된다. 소켓은 파일 디스크립터(file descriptor)로 관리되기 때문에 **커널 자원 낭비**도 발생하게된다. 특히나, **TIME_WAIT** 상태 누적되면 가용할 수 있는 포트의 수를 고갈될수 있다. 더 이상 새로운 클라이언트의 요청을 못받아드릴수 있다.

---
## 3. 해결 방안 강구

#### 1. TCP 연결 유지시 비용 절감

위의 문제를 해결하기 위해서 **클라이언트와의 TCP 연결을 유지**하고 **여러 요청을 처리하도록 설계 및 구현**하면된다. 

이전과 같이 클라이언트가 JS, PNG 파일 등을 다운로드를 포함하는 HTML 파일을 요청했을때, TCP 연결 시간과 연결 종료(3/4 way handshake)와 각 리소스 처리 시간이 0.1초라고 가정해보자. 그러면 HTML, JS, PNG 파일을 각각의 요청에 대해서 연결과 연결 끊기 작업을 해야하기 때문에 총 0.9초가 걸린다.
![](https://i.imgur.com/adraiEb.png)

위와 같이 매요청마다 TCP 3/4 way handshake을 처리한다면 굉장히 비효율적이다. 하나의 연결 내에서  HTML, JS, PNG 파일을 처리하는 생각을 해볼수 있다. 그러면 아래와 같이 0.5초만에 모두 처리할수 있으므로 이전보다 훨씬 시간이 단축된다. 특히나 웹서버는 수천 ~ 수만 클라이언트를 요청을 처리하고 다량의 트래픽이 발생할수록 연결과 해제 비용이 절감된다. 
![](https://i.imgur.com/9JKOKLy.png)

#### 2. TCP 연결 유지시 고려할 점

단, **클라이언트가 웹서버의 자원을 무기한 소모**하면 안되므로 **TCP 연결 유지 시간의 제한**이 필요하다. 또한 클라이언트가 **TCP 연결 동안에 무분별한 요청**을 보낼수 있으므로 **요청 개수에 대한 제한**이 필요하다.

이러한 문제는 **HTTP Keep-Alive 스펙**에도 명시되어있다. 이를 알아보면서 WAS에 지속 연결(Persistent Connection)을 지원하도록 구현해야한다.

#### 3. HTTP/1.1 Keep-Alive 스펙 따라가기

위에 언급한 내용에서 대해서 다음 HTTP/1.1 응답 메세지를 보면 알수 있다. **TCP 연결 유지 시간 제한**은 `Keep-Alive` 헤더의 `timeout`, **요청 처리 개수 제한** `max` 파라매터이다.
```bash
HTTP/1.1 200 OK
Connection: Keep-Alive
Content-Encoding: gzip
Content-Type: text/html; charset=utf-8
Date: Thu, 11 Aug 2016 15:23:13 GMT
Keep-Alive: timeout=5, max=1000
Last-Modified: Mon, 25 Jul 2016 04:32:39 GMT
Server: Apache

(body)
```

위에서 `Keep-Alive` 헤더는 서버가 클라이언트와의 연결을 5초간 유지하고, 연결이 닫히기 이전에 최대 1000 개의 HTTP 요청을 수행할수 있도록 설정됬다는 의미이다.

* `timeout`: 연결을 유지하는 최소한의 시간(초 단위)이다.
* `max`: 연결이 닫히기전에 전송될 수 있는 최대 요청 개수이다.

클라이언트가 전송한 HTTP 요청 메시지의 `Keep-Alive` 헤더는 커넥션을 유지하기를 바라는 요청일뿐이다. 그러므로 클라이언트로부터 서버가 `Keep-Alive` 요청을 받았다고 해서 무조건 그것을 따를 필요가 없다. 그래서 언제든지 `Keep-Alive` 커넥션을 끊을 수있으며, `Keep-Alive`의 `timeout`나 `max` 파라메터로 설정값대로 동작한다는 보장도 없다.
```bash
GET /index.html HTTP/1.1
Host: www.example.com
Connection: keep-alive
Keep-Alive: timeout=5, max=100
User-Agent: curl/8.5.0
Accept: text/html
```

HTTP/1.1의 지속 연결(Persistence Connection)은 기본으로 활성화 되어 있다. HTTP/1.1에서는 별도 설정을 하지 않는 한, 모든 커넥션을 지속 연결으로 취급한다. HTTP/1.1 애플리케이션은 HTTP 요청-응답이 끝난 다음 커넥션을 끊을려면 `Connection: close` 헤더를 명시해야한다. 

HTTP/1.1 클라이언트는 응답에 `Connection: close` 헤더가 없으면 응답 후에도 HTTP/1.1 커넥션을 계속 유지하자는 것으로 추정한다. 하지만 클라이언트와 서버는 언제든지 커넥션을 끊을 수 있다. `Connection: close`을 보내지 않는 것이 서버가 커넥션을 영원히 유지하겠다는 것을 뜻하지는 않는다.

HTTP/1.0은 기본적으로 connectionless 방식이지만, HTTP/1.1과의 호환을 위해 클라이언트와 서버가 keep-alive 기능을 지원한다면 지속 연결이 가능하다. 클라이언트는 Keep-Alive 옵션 설정을 해달라고 서버에게 알리기 위해 `Connection: Keep-Alive` 헤더를 명시해서 요청 메세지를 보내면 된다.

---
## 4. 문제 해결: HTTP Keep-Alive 구현

**TCP 연결 이후 클라이언트에서 끊지 않는다면 계속 유지된다.** 그러므로 TCP 연결 시간이 HTTP `Keep-Alive`의 `timeout` 값을 초과하면, 애플리케이션 계층(웹 서버)에서 TCP 연결을 끊어야한다. 

그렇다면 TCP 연결이 성립된 시점부터 연결 유지 시간의 트래킹이 필요하다. 즉, 서버에서 클라이언트와의 연결 이후부터 시간을 측정하여, 요청을 처리하다가 `Keep-Alive`의 `timeout` 값을 초과하면 TCP 연결을 끊는 로직으로 구현할 생각이었다.

#### 1. 어떠한 방식으로 TCP 소켓 연결을 끊으면 좋을까?

클라이언트와 연결된 소켓으로 읽기 메서드를 호출해서 클라이언트가 전송한 요청 메세지를 읽을 수 있다. 그런데 현재 내가 구현한 HTTP 웹서버 모델은 `java.net.Socket`을 사용한다. 이 객체는 `InputStream`을 상속받은 `SocketInputStream`으로 읽고 쓰는 **blocking** 방식이다. 그러므로 소켓 연결 이후에, **`read()`메서드를 호출하면 클라이언트의 요청이 올때까지 무기한 대기**할수 있다. 이는 **리소스 낭비** 문제가 발생할수 있다.
```java
public class Socket implements java.io.Closeable {
	private static class SocketInputStream extends InputStream {  
	    private final Socket parent;  
	    private final InputStream in;  
	    
	    SocketInputStream(Socket parent, InputStream in) {  
	        this.parent = parent;  
	        this.in = in;  
	    }  
	    
	    @Override  
	    public int read() throws IOException {  
	        byte[] a = new byte[1];  
	        int n = read(a, 0, 1);  
	        return (n > 0) ? (a[0] & 0xff) : -1;  
	    }  
	    
	    @Override  
	    public int read(byte[] b, int off, int len) throws IOException {  
	        try {  
	            return in.read(b, off, len);  
	        } catch (SocketTimeoutException e) {  
	            throw e;  
	        } catch (InterruptedIOException e) {  
	            Thread thread = Thread.currentThread();  
	            if (thread.isVirtual() && thread.isInterrupted()) {  
	                close();  
	                throw new SocketException("Closed by interrupt");  
	            }  
	            throw e;  
	        }  
	    }  
	    @Override  
	    public int available() throws IOException {  
	        return in.available();  
	    }  
	    @Override  
	    public void close() throws IOException {  
	        parent.close();  
	    }  
	}
}
```

#### 2. Blocking I/O 에 따른 유휴 연결로 인한 리소스 낭비 발생

* 클라이언트가 다음 요청을 보낼지 안 보낼지 모르는 상황에서 서버가 연결을 무한정 유지하면 **메모리, 스레드, 포트 등 자원이 고갈**될 수 있다.
* 웹서버는 수천~수만 개의 연결을 처리하므로 아무 작업도 하지 않고 대기만 하는 상태의 연결은 빨리 정리해야한다.

따라서 Blocking 방식에서 유후 연결로 인한 리소스 낭비를 방지하기 위해서는 **소켓 읽기시의 대기 시간에 대한 제한**을 두었다. 이처럼 실용적인 이유에서 소켓 읽기 시간의 타임아웃을 keep-alive 타임아웃으로 지정하였다.

#### 3. HTTP 스펙에서 Keep-Alive timeout에 대한 정책을 서버에 위임

- HTTP/1.1은 기본적으로 keep-alive을 사용하지만, 명시적으로 `Connection: close`가 없는 한 서버가 연결을 언제 끊을지는 **자유**이다.
- HTTP 스펙은 keep-alive 지속 시간에 대한 정책을 **서버에 위임**하고 있다.

따라서 하나의 TCP 연결에서 '**소켓 읽기시 blocking 시간**'을 **keep-alive의 timeout**으로 설정하는 것은 스펙을 위반하지 않고 **네트워크 자원 관리**도 가능하다. 허나 블로킹되므로 시간을 길게 설정하지 않도록 하는 것이 자원관리에 효율적일것이다.

#### 4. TCP 소켓 연결시간 Keep-Alive timeout 초과시 연결 해제 로직 작성

위의 내용을 통해서 HTTP Keep-Alive timeout 초과시, 연결 종료 로직은 다음과 같이 작성할수 있다.

만약 소켓 `read()` 시, timeout 내에 실패 -> **클라이언트의 유휴 상태**로 간주 -> **소켓 닫기**

그러면 소켓 `read()` 시, timeout 내에 실패 감지를 어떻게 하나?

#### 5. 소켓 읽기시 대기 시간 초과 감지를 어떻게 할까?

##### 1. Blocking I/O에 따른 대기 시간 측정의 복잡성

**소켓 읽기 작업은 Java API를 통해 시스템 콜이 호출**되어 수행되므로 low-level에서 수행된다. 근데 문제는 소켓 읽기 수행시 blocking 되므로 대기 시간을 측정하기가 어렵다.

**읽기 전용 스레드**를 생성해서 소켓 읽기를 호출하고, 실행 전후 시간을 측정한다면 가능하기는 하다. 다음처럼 소켓 읽기용 스레드를 생성하고 읽기 작업을 비동기로 수행한다면, 소켓 읽기용 스레드 실행 전후로 측정할수 있다. 
1. 클라이언트 요청 처리 스레드 (동기)
2. 소켓 읽기용 스레드 (비동기)
3. 클라이언트 요청 처리 스레드 (동기)

소켓 읽기용 스레드 실행 전후로 keep-alive timeout 시간동안 기다린 후에 초과되면, 소켓 읽기용 스레드에 인터럽트를 발생(`thread.interrupt()`호출)시켜서 스레드 실행을 중단시킬수 있다. 

하지만 소켓 읽기는 빈번히 발생하는데 이때마다 스레드를 생성해서 실행하는 것은 **context switching, GC 사이클, 많은 스레드 수에 따른 스케줄링 복잡성**이 증가한다. 게다가 **스레드 객체는 OS 관리용 정보(thread state, thread id) , CPU 관련 정보(program counter, register), 자원 관련 정보(memory limit, list of open files) 등 OS 커널 수준의 TCB/PCB 등 시스템 구조체**가 필요하기 때문에 초기화시에나 상태 변경시에 많은 리소스가 발생한다. 이로써 많은 리소스가 발생하여 웹서버의 성능이 저하될수있다

**따라서 이 방법을 구현하는 것은 복잡성이 올라가고 많은 OS 리소스가 발생할수있으므로 다른 방법을 찾았다.**

##### 2. Java API의 메서드를 사용한 대기 시간 측정 

이처럼 소켓 읽기와 같은 OS의 동작은 Java API를 통해 호출되고 예기치 않은 상황이 발생되면 예외를 던져 상위 호출자로 전파한다. 그래야 애플리케이션 레벨에서 어떠한 이벤트가 발생했는지 알수있기 때문이다.

`java.net.Socket.SocketInputStream`의 코드를 보아도 알수 있다. `read(byte[] b, int off, int len)` 메서드를 보면, `SocketTimeoutException` 예외를 `catch`하는 것을 알수 있다. 그러면 timeout을 설정하는 메서드도 있을 것이다. 실제로 `java.net.Sokcet` 클래스의 `setSoTimeout(int timeout`) 메서드가 있었다.
```java

private static class SocketInputStream extends InputStream {  
    private final Socket parent;  
    private final InputStream in;  
    SocketInputStream(Socket parent, InputStream in) {  
        this.parent = parent;  
        this.in = in;  
    }  
    
    @Override  
    public int read() throws IOException {  
        byte[] a = new byte[1];  
        int n = read(a, 0, 1);  
        return (n > 0) ? (a[0] & 0xff) : -1;  
    }  
    
    @Override  
    public int read(byte[] b, int off, int len) throws IOException {  
        try {  
            return in.read(b, off, len);  
        } catch (SocketTimeoutException e) {  
            throw e;  
        } catch (InterruptedIOException e) {  
            Thread thread = Thread.currentThread();  
            if (thread.isVirtual() && thread.isInterrupted()) {  
                close();  
                throw new SocketException("Closed by interrupt");  
            }  
            throw e;  
        }  
    }  
    // ...
}
```

#### 6. Keep-Alive 지원하기 위한 timeout 처리

클라이언트와 연결된 `java.net.Sokcet` 클래스의 `SocketInputStream`가 데이터를 읽는 작업(`read`)에 대한 시간 제한(timeout)을 설정하는 `setSoTimeout()` 메서드이다. 
```java
// SokcetInputStream이 데이터를 읽는 작업에 대한 타임아웃을 설정
public void setSoTimeout(int timeout) throws SocketException {  
    if (isClosed())  
        throw new SocketException("Socket is closed");  
    if (timeout < 0)  
        throw new IllegalArgumentException("timeout can't be negative");  
    getImpl().setOption(SocketOptions.SO_TIMEOUT, timeout);  
}
```

`Sokcet` 클래스의 `getSoTimeout()` 메서드는  `SocketInputStream`가 데이터를 읽는 작업에 대한 timeout을 알수 있다. 해당 timeout은 기본적으로 **0**으로 설정되어 있으며, 이는 timeout이 없음을 의미한다.
```java
public int getSoTimeout() throws SocketException {  
    if (isClosed())  
        throw new SocketException("Socket is closed");  
    Object o = getImpl().getOption(SocketOptions.SO_TIMEOUT);  
    /* extra type safety */  
    if (o instanceof Integer i) {  
        return i.intValue();  
    } else {  
        return 0;  
    }  
}
```

이로써  HTTP의 지속 연결을 지원하기 위해 `Socket.setSoTimeout(int timeout)` 메서드를 호출해서 `Keep-Alive`의 `timeout`을 설정하도록 했다. 그러면 `Socket` 객체의 읽기 작업시에 `timeout` 값을 초과하게 되면, `SocketTimeoutException`을 던져져서 이를 `catch` 한 후에 로깅하고 `Socket`을 `close()`해주면된다.

이를 통해, 서버에서 지정한 HTTP 웹서버의 `Keep-Alive`의 `timeout` 값을 초과한다면, 소켓을 닫아서 클라이언트와 연결을 종료할수 있다.

#### 7. Keep-Alive 지원하기 위한 max 처리

지속 연결에서 클라이언트의 무분별한 요청 방지를 위해 `Keep-Alive`의 `max`값을 지원해서 요청 처리 개수를 제한해야한다.

* 반복문으로 지속 연결에 대한 요청을 여러번 처리할수 있도록 한다.
* 반복문이 한번 돌때마다 카운팅해서 max 값에 도달하면 TCP 연결을 끊도록한다.

마찬가지로 서버 개발자가 지정한 HTTP 웹서버의 `Keep-Alive`의 `max` 값을 초과한다면, 소켓을 닫아서 클라이언트와 연결을 종료할수 있다.

#### 8. Keep-Alive 지원하는 코드 구현

다음은 지속 연결(Keep-Alive)을 지원하는데 필요한 주요 클래스를 구현한 내용이다.
##### 1. HTTP 버전에 상관없이 공통으로 요청을 처리하는 추상화 부모 클래스

* **연결 시간 타임아웃 시작**: `AbstractHttpProcessor.process()`에서 `socketWrapper.setConnectionTimeout()`로 연결 시간을 설정한다. 이는 내부적으로 캡슐화된`Socket` 객체의 `setSoTimeout()`를 호출한다.
* **연결 시간 타임아웃 초과**: 서버에서 설정했던 Keep-Alive의 timeout 값으로 설정된 소켓 읽기 시간이 초과되어서  `SocketTimeoutException`이 발생하면, `AbstractHttpProcessor`의 `processException()`메서드에서 예외 객체를 로깅하고 `REQUEST_TIMEOUT` status code로 응답을 보내도록했다.
```java
public abstract class AbstractHttpProcessor implements HttpProcessor {  
    private static final Logger log = LoggerFactory.getLogger(AbstractHttpProcessor.class);  
    protected final RequestFacade requestFacade;  
    protected final Http11ResponseFacade responseFacade;  
    protected final HttpMapper mapper;  
  
    protected AbstractHttpProcessor(HttpMapper mapper, HttpConfig config) {  
        this.mapper = mapper;  
        this.requestFacade = new RequestFacade(config.getHttpReqConfig());  
        this.responseFacade = new Http11ResponseFacade(config.getHttpResConfig());  
    }  
  
    @Override  
    public SocketState process(SocketWrapper<?> socketWrapper) {  
        if (socketWrapper == null) {  
            throw new IllegalArgumentException("SocketWrapper is null");  
        }  
        SocketState state = CLOSED;  
        setSocketWrapper(socketWrapper);  
        try {  
            recycle();  
socketWrapper.setConnectionTimeout(socketWrapper.getConfigConnectionTimeout());
            state = service(socketWrapper);  
        } catch (Exception e) {  
            processException(e);  
            recycle(); // shouldn't call when upgrading protocol  
        } finally {  
            log.info("Process count: {}", socketWrapper.getKeepAliveCount());  
        }  
        return state;  
    }  
    
    private void processException(Exception e) {  
        switch (e) {  
            case IllegalArgumentException illegalArgumentException -> { // wrong input from client  
                sendError(HttpStatus.BAD_REQUEST, e.getMessage());  
            } case SocketTimeoutException socketTimeoutException -> {  
                sendError(HttpStatus.REQUEST_TIMEOUT, e.getMessage());  
            } case SocketException socketException -> {               
                log.error("Socket was read or write after the client closed connection: ", e);  
            } case null, default -> { // IOException, RuntimeException, Exception  
                assert e != null;  
                sendError(HttpStatus.INTERNAL_SERVER_ERROR, e.getMessage());  
            }  
        }  
    }  
  
    private void sendError(HttpStatus status, String errorMessage) {  
        log.error("HTTP status: {} {}, Reason: {}", String.valueOf(status.getCode()), status.getMessage(), errorMessage);  
        try {  
            responseFacade.addConnection(false);  
            if (status.getCode() >= 500) {  
                responseFacade.sendError(status, status.getMessage());  
            } else if (status.getCode() >= 400) {  
                responseFacade.sendError(status, errorMessage);  
            }  
            responseFacade.flush();  
        } catch (IOException e) {  
            log.error("Failed to send error response: {}", e.getMessage());  
        }  
    }
  
    abstract protected void recycle();  
  
    protected void recycleFacade() {  
        requestFacade.recycle();  
        responseFacade.recycle();  
    }  
  
    protected HttpMapper getHttpMapper() {  
        return mapper;  
    }  
  
    abstract protected void setSocketWrapper(SocketWrapper<?> socketWrapper);  
  
    protected abstract SocketState service(SocketWrapper<?> socketWrapper) throws IOException;  
  
    protected abstract boolean shouldKeepAlive(SocketWrapper<?> socketWrapper);   
}
```

##### 2. HTTP/1.0와 HTTP/1.1 요청을 처리하는 객체

* **Keep-Alive Max 처리**: 응답헤더로 설정하는 `Keep-Alive`의 `max` 만큼, `Http11Processor.service()`에서 반복문을 사용해 여러 요청을 처리한다.
* **Keep-Alive Timeout 갱신**: 요청 처리마다 `Keep-Alive`의 `timeout`에 대한 유휴 시간을 갱신을 해야하므로, `service()`에서 요청을 처리할때마다 `resetKeepAliveTimeout()`를 호출해서 소켓 연결 시간을 reset했다.
* **Keep-Alive 적용 유무 판단**: `shouldNext(socketWrapper)`를 호출해서 Keep-Alive 적용 유무를 판단하고 `Connection`와 `Keep-Alive` 헤더 필드를 실는다.
```java
public class Http11Processor extends AbstractHttpProcessor {  
    private static final Logger log = LoggerFactory.getLogger(Http11Processor.class);  
  
    private final Http11InputBuffer inputBuffer;  
    private final TmpBufferedOutputStream tempBufferOutputStream;  
  
    public Http11Processor(HttpConfig config) {  
        super(config);  
        this.inputBuffer = new Http11InputBuffer(config.getHttpReqConfig().getRequestHeaderMaxSize());  
        this.requestHandler.setInputBuffer(this.inputBuffer);  
        this.tempBufferOutputStream = new TmpBufferedOutputStream();  
        this.responseHandler.setOutputStream(this.tempBufferOutputStream);  
    }  
  
    @Override  
    protected void recycle() {  
        inputBuffer.recycle();  
        tempBufferOutputStream.recycle();  
        super.recycleHandler();  
    }  
  
    protected boolean shouldKeepAlive(SocketWrapperBase<?> socketWrapper) {  
        return isRequestKeepAlive() && isSeverKeepAlive(socketWrapper);  
    }  
  
    private boolean shouldNext(SocketWrapperBase<?> socketWrapper) throws IOException {  
        boolean isKeepAlive = shouldKeepAlive(socketWrapper);  
        responseHandler.addConnection(isKeepAlive);  
        if (isKeepAlive) {  
            responseHandler.addKeepAlive(socketWrapper.getConfigKeepAliveTimeout(), socketWrapper.getConfigMaxKeepAliveRequests());  
        }  
        return isKeepAlive;  
    }  
  
    private boolean isSeverKeepAlive(SocketWrapperBase<?> socketWrapper) {  
        return !isReachedMax(socketWrapper.incrementKeepAliveCount(), socketWrapper.getConfigMaxKeepAliveRequests());  
    }  
  
    private static boolean isReachedMax(int currentCount, int maxCount) {  
        return currentCount >= maxCount;  
    }  
  
    private boolean isRequestKeepAlive() {  
        String connectionValue = this.requestHandler.getHeader("connection");  
        if (this.requestHandler.getProtocol().equals("HTTP/1.1")) {  
            return !(connectionValue != null && connectionValue.equals("close"));  
        }  
        return this.requestHandler.getProtocol().equals("HTTP/1.0") && (connectionValue != null && connectionValue.equals("keep-alive"));  
    }  
  
    @Override  
    protected void setSocketWrapper(SocketWrapperBase<?> socketWrapper) {  
        inputBuffer.init(socketWrapper);  
        tempBufferOutputStream.init(socketWrapper); // later -> outputBuffer.init(socketWrapper);  
    }  
  
    protected SocketState service(SocketWrapperBase<?> socketWrapper, HttpApiMapper httpApiMapper) throws IOException {  
        SocketState state = OPEN;  
        while (state == OPEN) {  
            if (!inputBuffer.parseHeader(requestHandler.getRequest())) {  
                return CLOSED;  
            } else if (isUpgradeRequest(socketWrapper)) {  
                // Current ignore HTTP/1.1 upgrade request, processing as HTTP/1.1 (Later support HTTP/2.0)  
                state = UPGRADING;  
                // 1. upgradeToken(); // upgradeToken = getHeader(Upgrade) & getHeader(HTTP2-Settings);  
                // 2. sendUpgrade(); // HTTP/1.1 response 101 status                // 3. break;                // After client preface request -> response as HTTP/2.0 using Http2Processor            
            } else if (!shouldNext(socketWrapper)) {  
                state = CLOSED;  
            }  httpApiMapper.getHttpApiHandler(requestHandler.getPath()).service(requestHandler, responseHandler);  
            responseHandler.flush();    
            recycle();  
            resetKeepAliveTimeout(socketWrapper, state);  
        }  
        return state;  
    }  
  
    private void resetKeepAliveTimeout(SocketWrapperBase<?> socketWrapper, SocketState state) throws IOException {  
        if (state == OPEN) {  
            socketWrapper.setConnectionTimeout(socketWrapper.getConfigKeepAliveTimeout());  
        }  
    }  
  
    private boolean isUpgradeRequest(SocketWrapperBase<?> socketWrapper) {  
        return requestHandler.getHeader("upgrade") != null;  
    }  
  
  
//    private void sendUpgrade() {  
//  
//    }  
}
```

1. **Keep-Alive을 적용 해야하는지 판단하는 메서드**
	Keep-Alive을 적용 해야하는지 판단하는 메서드는 클라이언트측과 서버측 2가지로 나뉘었다.
	* 클라이언트가 보낸 요청 헤더의 `Connection` 헤더 필드와 HTTP 1.0/1.1에 따라 Keep-Alive 적용 판단
	* 서버에서 요청 처리 제한 개수에 따라  Keep-Alive 적용 판단
	```java
	protected boolean shouldKeepAlive(SocketWrapper<?> socketWrapper) {  
	    return isRequestKeepAlive() && isSeverKeepAlive(socketWrapper);  
	}
	```

2. **요청 헤더의 Connection 헤더 필드에 따라 Keep-Alive 적용 판단**

	아래의 HTTP/1.1 표준 (RFC 7230) - Persistent Connection (Keep-Alive) 정책을 준수해서 요청 헤더의 `Connection` 헤더 필드의 값에 따라 Keep-Alive을 적용 유무를 판단하는 로직을 작성하였다.
	
	| HTTP 버전  | Connection 헤더 | 결과         | 이유                 |
	| -------- | ------------- | ---------- | ------------------ |
	| HTTP/1.1 | (없음)          | Keep-Alive | 1.1은 기본 Keep-Alive |
	| HTTP/1.1 | close         | 종료         | 명시적 종료 요청          |
	| HTTP/1.1 | keep-alive    | Keep-Alive | 명시적 유지 요청          |
	| HTTP/1.0 | (없음)          | 종료         | 1.0은 기본 종료         |
	| HTTP/1.0 | keep-alive    | Keep-Alive | 명시적 유지 요청          |
	| HTTP/1.0 | close         | 종료         | 명시적 종료 요청          |
	
	```java
	private boolean isRequestKeepAlive() {  
	    String connectionValue = this.requestFacade.getHeader("connection");  
	    if (this.requestFacade.getProtocol().equals("HTTP/1.1")) {  
	        return !(connectionValue != null && connectionValue.equals("close"));  
	    }  
	    return this.requestFacade.getProtocol().equals("HTTP/1.0") && (connectionValue != null && connectionValue.equals("keep-alive"));  
	}
	```

3. **요청 처리 개수에 따라 Keep-Alive 적용 판단**

	요청이 들어올때 마다 개수를 카운트하여, 응답 헤더로 설정하는 `Keep-Alive` 헤더 필드의 `max` 값을 넘는지 판단하는 메서드를 구현하였다. 이를 통해 서버에서 Keep-Alive를 유지할지 말지 판단한다.
	```java
	private boolean isSeverKeepAlive(SocketWrapper<?> socketWrapper) {  
	    return !isReachedMax(socketWrapper.incrementKeepAliveCount(), socketWrapper.getConfigMaxKeepAliveRequests());  
	}  
	  
	private boolean isReachedMax(int currentCount, int maxCount) {  
	    return currentCount >= maxCount;  
	}
	```

