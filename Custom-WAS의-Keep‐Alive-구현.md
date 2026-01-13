## 문제 발생 시나리오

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

#### 서버의 요청 처리 결과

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

#### 클라이언트의 요청 결과

이때는 HTML 태그에 대해서 잘 알지 못했기 때문에 브라우저가 `index.html`요청에 의해서 여러개의 요청을 전송한다고 생각하지 못했다. 개발자 도구로 확인해보니 브라우저가 이미지에 대해서 개별적인 HTTP 요청을 보낸것을 알았다. 

클라이언트는 `index.html` 파일 요청시 이미지 파일 8개를 포함하여 총 9개의 요청을 보내며, 다운로드하는 총 용량은 **약 228 KB**이다. 
![](https://i.imgur.com/UaMnE86.png)

즉, 브라우저가 HTML 파싱 중 `<img src="...">` 태그로 확인하고 각 `src` 속성에 대해 개별적인 연결시도 후 요청을 한것이다.

이처럼 **HTML 안에 외부 리소스(이미지, CSS, JS 등)가 있으면, 각 리소스마다 별도 요청이 발생**하는 것을 깨달
았다. 이는 하나의 요청에 대해 필요한 리소스를 제공받기위해 여러 TCP 소켓 연결을 맺는다는 것이다.

---
## 문제

#### 값비싼 TCP 연결과 해제 비용

클라이언트와 서버 애플리케이션간의 통신을 위해서는 TCP 연결이 필요하고, 요청이 처리된 이후에는 연결 리소스 제거를 위해서 연결 해제가 필요하다.

**문제는 내가 구현한 웹서버는 하나의 연결에 대해서 하나의 요청만을 처리하기 때문에 이는 매 요청마다 TCP 3와 4 Way Handshake 비용 발생시킨다.** 이 작업은 물리적으로 멀리 떨어진 클라이언트와 서버간에 네트워크 통신이 3 + 4번이나 필요하기 때문이다. 이로 인해 매번 요청마다 TCP 3와 4 way handshake을 해야되서 요청 처리 시간이 늘어난다. 
![](https://i.imgur.com/e2ItWWL.png)

#### 커널 자원 낭비

매 요청마다 소켓을 생성하게 되면 OS 래벨의 자원도 낭비하게 된다. 소켓은 파일 디스크립터(file descriptor)로 관리되기 때문에 **커널 자원 낭비**도 발생하게된다. 특히나, **TIME_WAIT** 상태 누적되면 가용할 수 있는 포트의 수를 고갈될수 있다. 더 이상 새로운 클라이언트의 요청을 못받아드릴수 있다.

---
## 해결 방안 강구

위의 문제를 해결하기 위해서 클라이언트와의 TCP 연결을 유지하고 여러 요청을 처리하도록 설계 및 구현하면된다. 

이전과 같이 클라이언트가 JS, PNG 파일 등을 다운로드를 포함하는 HTML 파일을 요청했을때, TCP 연결 시간과 연결 종료(3/4 way handshake)와 각 리소스 처리 시간이 0.1초라고 가정해보자. 그러면 HTML, JS, PNG 파일을 각각의 요청에 대해서 연결과 연결 끊기 작업을 해야하기 때문에 총 0.9초가 걸린다.
![](https://i.imgur.com/adraiEb.png)

위와 같이 매요청마다 TCP 3/4 way handshake을 처리한다면 굉장히 비효율적이다. 하나의 연결 내에서  HTML, JS, PNG 파일을 처리하는 생각을 해볼수 있다. 그러면 아래와 같이 0.5초만에 모두 처리할수 있으므로 이전보다 훨씬 시간이 단축된다. 특히나 웹서버는 수천 ~ 수만 클라이언트를 요청을 처리하고 다량의 트래픽이 발생할수록 연결과 해제 비용이 절감된다. 
![](https://i.imgur.com/9JKOKLy.png)

**단, 클라이언트가 웹서버의 자원을 무기한 소모하면 안되므로 TCP 연결 유지 시간에 대한 제한이 필요하다. 또한 클라이언트가 TCP 연결 유지 동안에 무분별한 요청을 보낼수 있으므로 요청 개수에 대한 제한이 필요하다.**

이러한 문제는 **HTTP Keep-Alive 스펙**에도 명시되어있다. 이를 알아보면서 WAS에 지속 연결(Persistent Connection)을 지원하도록 구현해야한다.

#### HTTP/1.1 Keep-Alive 스펙 따라가기

위에 언급한 내용에서 대해서 다음 HTTP/1.1 응답 메세지를 보면 알수 있다. **TCP 연결 유지 시간에 대한 제한**은 `Keep-Alive` 헤더의 `timeout`, **요청 처리 개수 제한** `max` 파라매터이다.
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

HTTP의 `Keep-Alive` 헤더는 커넥션을 유지하기를 바라는 요청일뿐이다. 그러므로 클라이언트로부터 서버가 `Keep-Alive` 요청을 받았다고 해서 무조건 그것을 따를 필요가 없다. 그래서 언제든지 `Keep-Alive` 커넥션을 끊을 수있으며, `Keep-Alive`의 `timeout`나 `max` 파라메터로 설정값대로 동작한다는 보장도 없다.

위에서 `Keep-Alive` 헤더는 서버가 클라이언트와의 연결을 5초간 유지하고, 연결이 닫히기 이전에 최대 1000 개의 HTTP 요청을 수행할수 있도록 설정됬다는 의미이다.

* `timeout`: 연결을 유지하는 최소한의 시간(초 단위)이다.
* `max`: 연결이 닫히기전에 전송될 수 있는 최대 요청 개수이다.

HTTP/1.1의 지속 연결(Persistence Connection)은 기본으로 활성화 되어 있다. HTTP/1.1에서는 별도 설정을 하지 않는 한, 모든 커넥션을 지속 연결으로 취급한다. HTTP/1.1 애플리케이션은 HTTP 요청-응답(트랜잭션)이 끝난 다음 커넥션을 끊을려면 `Connection: close` 헤더를 명시해야한다. 

HTTP/1.1 클라이언트는 응답에 `Connection: close` 헤더가 없으면 응답 후에도 HTTP/1.1 커넥션을 계속 유지하자는 것으로 추정한다. 하지만 클라이언트와 서버는 언제든지 커넥션을 끊을 수 있다. `Connection: close`을 보내지 않는 것이 서버가 커넥션을 영원히 유지하겠다는 것을 뜻하지는 않는다.

HTTP/1.0은 기본적으로 connectionless 방식이지만, HTTP/1.1과의 호환을 위해 클라이언트와 서버가 keep-alive 기능을 지원한다면 지속 연결이 가능하다. 클라이언트는 Keep-Alive 옵션 설정을 해달라고 서버에게 알리기 위해 `Connection: Keep-Alive` 헤더를 명시해서 요청 메세지를 보내면 된다.

---
## 문제 해결: HTTP Keep-Alive 구현

OS의 TCP 스택에서 TCP 연결은 명시적으로 끊기지 않는 한 계속 유지된다. 그러므로 TCP 연결 시간이 HTTP `Keep-Alive`의 `timeout` 값을 초과하면, 애플리케이션 계층(웹 서버)에서 TCP 연결을 끊어야한다.

그렇다면 TCP 연결이 성립된 시점부터 연결이 유지 되는 시간에 대한 트래킹이 필요하다. 즉, 서버에서 클라이언트와의 연결 이후부터 시간을 측정하여, 요청을 처리하다가 `Keep-Alive`의 `timeout` 값을 초과하면 TCP 연결을 끊어야한다. 

#### 그러면 어떠한 방식으로 클라이언트와의 TCP 소켓 연결을 끊으면 좋을까?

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

#### Blocking I/O 에 따른 유휴 연결로 인한 리소스 낭비 발생

* 클라이언트가 다음 요청을 보낼지 안 보낼지 모르는 상황에서, 서버가 연결을 무한정 유지하면 **메모리, 스레드, 포트 등 자원이 고갈**될 수 있다.
* 웹서버는 수천~수만 개의 연결을 처리하므로, 아무 작업도 하지 않고 대기만 하는 상태의 연결은 빨리 정리해야한다.

따라서 Blocking 방식에서 유후 연결로 인한 리소스 낭비를 방지하기 위해서는 **소켓 읽기시의 대기 시간에 대한 제한**을 두었다. 이처럼 실용적인 이유에서 소켓 읽기 시간에 대한 타임아웃을 keep-alive 타임아웃으로 지정하였다.

#### HTTP 스펙에서 Keep-Alive timeout에 대한 정책을 서버에 위임

- HTTP/1.1은 기본적으로 keep-alive을 사용하지만, 명시적으로 `Connection: close`가 없는 한 서버가 연결을 언제 끊을지는 **자유**이다.
- HTTP 스펙은 keep-alive 지속 시간에 대한 정책을 **서버에 위임**하고 있다.

따라서 하나의 TCP 연결에서 '**소켓 읽기시의 대기 시간**'을 **keep-alive의 timeout**으로 설정하는 것은 스펙을 위반하지 않고 **네트워크 자원 관리 최적화**도 가능하다.

#### TCP 소켓 연결시간 Keep-Alive timeout 초과시 연결 해제 로직 작성

위의 내용을 통해서 HTTP Keep-Alive timeout 초과시, 연결 종료 로직은 다음과 같이 작성할수 있다.

만약 소켓 `read()` 시, timeout 내에 실패 → **클라이언트는 유휴 상태**로 간주 → **소켓 close**

그러면 소켓 `read()` 시, timeout 내에 실패 감지를 어떻게 하나?

#### 소켓 읽기시 대기 시간 초과 감지를 어떻게 할까?

**소켓 읽기 작업은 Java API를 통해 시스템 콜이 호출되어 수행되므로 low-level에서 수행된다. 근데 문제는 소켓 읽기 수행시 blocking 되므로 대기 시간을 측정하기가 어렵다.**

그러나 개별적으로 스레드를 생성해서 소켓 읽기를 수행시키고 스레드 실행 전후 시간을 측정한다면 가능하기는 하다.

다음처럼 소켓 읽기를 위한 스레드를 생성하고 비동기로 수행한다면, 소켓 읽기용 스레드 실행 전후로 측정할수 있다. 소켓 읽기 작업을 요청(메서드 호출)한 스레드가 blocking 되지 않기 때문이다.
1. 클라이언트 요청 처리 스레드 (동기)
2. 소켓 읽기용 스레드 (비동기)
3. 클라이언트 요청 처리 스레드 (동기)

소켓 읽기용 스레드 실행 전후로  keep-alive timeout 시간동안 기다린 후에 초과되면, 소켓 읽기용 스레드에 인터럽트를 발생(`thread.interrupt()`호출)시켜서 스레드 실행을 중단시킬수 있다.

하지만 소켓 읽기는 빈번히 발생하는데 이때 마다 스레드를 생성해서 실행하는 것은 **context switching, GC 사이클, 많은 스레드 수에 따른 스케줄링 복잡성**이 증가한다. 게다가 **스레드 객체는 OS 관리용 정보(thread state, thread id) , CPU 관련 정보(program counter, register), 자원 관련 정보(memory limit, list of open files) 등 OS 커널 수준의 TCB/PCB 등 시스템 구조체**가 필요하기 때문에 초기화시에나 상태 변경시에 많은 리소스가 발생한다.

**따라서 이 방법은 많은 리소스가 발생하여 웹서버의 성능이 저하되므로 사용하면 안된다.**

이처럼 소켓 읽기와 같은 OS의 동작은 Java API를 통해 호출되고 예기치 않은 상황이 발생되면 예외를 던져 상위 호출자로 전파한다. 그래야 애플리케이션에서 어떠한 이벤트가 발생했는지 알수있기 때문이다.

`java.net.Socket.SocketInputStream`의 코드를 보아도 알수 있다. `read(byte[] b, int off, int len)` 메서드를 보면, `SocketTimeoutException` 예외를 `catch`하는 것을 알수 있다. 그러면 timeout을 설정하는 메서드도 있을 것이다.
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

#### Keep-Alive 지원하기 위한 timeout 처리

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

이를 통해, 서버 개발자가 지정한 HTTP 웹서버의 `Keep-Alive`의 `timeout` 값을 초과한다면, 소켓을 닫아서 클라이언트와 연결을 종료할수 있다.

#### Keep-Alive 지원하기 위한 max 처리

지속 연결에서 클라이언트의 무분별한 요청 방지를 위해 `Keep-Alive`의 `max`값을 지원해서 요청 처리 개수를 제한해야한다.

* 반복문으로 지속 연결에 대한 요청을 여러번 처리할수 있도록 한다.
* 반복문이 한번 돌때마다 카운팅해서 max 값에 도달하면 TCP 연결을 끊도록한다.

마찬가지로 서버 개발자가 지정한 HTTP 웹서버의 `Keep-Alive`의 `max` 값을 초과한다면, 소켓을 닫아서 클라이언트와 연결을 종료할수 있다.

#### HTTP/1.1 Keep-Alive 지원하는 웹서버 코드 구현

다음은 `Keep-Alive` 기능을 지원하는 HTTP/1.1 요청 처리 객체의 핵심 코드와 간단한 설명이다.

내가 구현한 웹서버는 요청당 하나의 요청 처리 스레드를 할당하는 구조이다. 따라서 `Runnable` 구현체에 하나의 소켓을 할당한다.

* 서버 개발자가 `Keep-Alive`에 대한 `timeout`과 `max` 설정 값은 `SocketConfig`에서 저장하도록하였다.  
* Blocking/Non-Blocking을 지원하는 소켓을 모두 다루기 위해서 TCP 소켓을 추상화한것을 제네릭을 사용해서 `SocketWrapperBase<E>`을 작성하였다.
* `SocketWrapperBase<E>` 객체는 `SocketAttribute`를 참조해서 `Keep-Alive` 설정 값을 가져오도록하였다. 이를 통해 `SocketWrapperBase`의 메서드 호출만으로 `Keep-Alive` 설정값이 적용되도록 캡술화하였다. 
* `BioSocketWrapper` 클래스는 타입 파라미터로 Blocking I/O를 수행하는 `java.net.Socket` 객체를 캡슐화한 클래스이다.

```java
public class BioSocketWrapper extends SocketWrapperBase<Socket> {  
    private static final Logger log = LoggerFactory.getLogger(BioSocketWrapper.class);  
  
    public BioSocketWrapper(Socket socket, SocketAttribute config) throws SocketException {  
        super(socket, config);  
    }  
  
    // 클라와 연결된 소켓 버퍼(TCP Buffer)에 데이터가 입력될때까지 blocking (즉, 클라이언트가 보낸 데이터가 보낼때까지 blocking 됨)  
    @Override  
    public int read(byte[] buffer, int off, int len) throws IOException {  
        return socket.getInputStream().read(buffer, off, len);  
    }  
  
    // 클라와 연결된 소켓 버퍼(TCP Buffer)에 데이터를 출력될때까지 blocking (즉, 소켓 버퍼가 꽉차서 못보낼때까지 blocking 됨)  
    @Override  
    public void write(byte[] buffer, int off, int len) throws IOException {  
        socket.getOutputStream().write(buffer, off, len);  
    }  
  
    @Override  
    public void close() throws IOException {  
        if (!socket.isClosed()) {  
            socket.close();  
            log.debug("Socket closed [Client: {}, Port: {}]",  
                    socket.getInetAddress(), socket.getPort());  
        }  
    }  
  
    @Override  
    public void flush() throws IOException {  
        socket.getOutputStream().flush();  
    }  
  
    @Override  
    public boolean isConnected() { return !isClosed() && socket.isConnected(); }  
  
    @Override  
    public boolean isClosed() { return socket.isClosed(); }  
  
    @Override  
    public void setConnectionTimeout(int connectionTimeout) throws SocketException {  
        socket.setSoTimeout(connectionTimeout);  
        log.debug("Start connection timeout: {} [Client IP: {}]", connectionTimeout, socket.getInetAddress());  
    }  
  
    @Override  
    public void setReceiveBufferSize(int receiveBufferSize) throws IOException {  
        socket.setReceiveBufferSize(receiveBufferSize);  
    }  
  
    @Override  
    public void setSendBufferSize(int sendBufferSize) throws IOException {  
        socket.setSendBufferSize(sendBufferSize);  
    }  
}
```

* `SocketTaskHandler`의 `run()`에서 `socketWrapper.startConnectionTimeout()`를 호출하면, `Keep-Alive`의 `timeout`값이 저장된 `SocketWrapperBase` 서브 클래스인 `BioSocketWrapperBase`의 내부에서 `Socket` 객체의 `setSoTimeout()`를 호출하도록하였다. 이로써 `Keep-Alive`의 `timeout`값이 적용될수있다.

```java
public interface SocketTask extends Runnable {  
    SocketWrapper<?> getSocketWrapper();  
    void setSocketWrapper(SocketWrapper<?> socketWrapper);  
}
  
public class SocketTaskHandler implements SocketTask {  
    private static final Logger log = LoggerFactory.getLogger(SocketTaskHandler.class);  
    private SocketWrapper<?> socketWrapper;  
    private final HttpProtocolHandler protocolHandler;  
  
    public SocketTaskHandler(HttpProtocolHandler protocolHandler) {  
        this.protocolHandler = protocolHandler;  
    }  
  
    @Override  
    public void run() {  
        try {  
            SocketState state = SocketState.OPEN;  
            HttpProcessor processor = this.protocolHandler.getProcessor(); // 기본 default HTTP/1.1;            getSocketWrapper().setConnectionTimeout(socketWrapper.getConfigConnectionTimeout());  
            while (state == SocketState.OPEN) {  
                state = processor.process(socketWrapper);  
                if (state == SocketState.CLOSED) {  
                    protocolHandler.release(processor);  
                } else if (state == SocketState.UPGRADING) {  
                    // 1. 파싱된 요청 데이터 객체(internal.RequestHeader)의 복사본을 가지고 헤더에서 h2 관련 데이터 가져와서(AbstractProcessor.getUpgradeToken()) HTTP/2 설정  
                    // 2. 필요한 스트림의 개수 만큼 Http2Processor 생성  
                    // 3. 소켓 연결 시간 다시 설정  
  
                    // 다음 코드만 추가하고, 필요한 스트림 개수만큼 while 문 반복  
                    // ulti stream 처리를 위해 process 비동기 메서드로 변환필요, process 실행 이후 동기적으로 release 메서드 호출 필요  
                    // processor = this.protocolHandler.getProcessor("HTTP/2.0");  
                }  
  
            }  
        } catch (IOException e) {  
            log.error("Set connection timeout but socket is already closed: ", e);  
        } catch (RuntimeException e) {  
            log.error("Runtime exception occurred: ", e);  
        } finally {  
            terminate();  
        }  
    }  
  
    private void terminate() {  
        try {  
            getSocketWrapper().close();  
        } catch (IOException e) {  
            log.error("Failed to close socket - Socket State CLOSED: {}", e.getMessage());  
        } finally {  
            socketWrapper = null; // SocketTaskHandler 구현체는 풀링되어 큐에 저장되므로 SocketWrapper 구현체가 메모리 낭비되므로 null 값 할당  
        }  
    }  
  
    @Override  
    public SocketWrapper<?> getSocketWrapper() {  
        if (socketWrapper == null) {  
            throw new IllegalStateException("Socket wrapper is not initialized");  
        }  
        return socketWrapper;  
    }  
  
    @Override  
    public void setSocketWrapper(SocketWrapper<?> socketWrapper) {  
        if (socketWrapper == null) {  
            throw new IllegalStateException(getClass().getName() + ": Socket wrapper is null");  
        }  
        this.socketWrapper = socketWrapper;  
    }  
}
```

* `AbstractHttpProcessor`을 상속받은 `Http11Processor`의 `service()`에서 반복문으로 하나의 연결에서 클라이언트의 여러 요청을 `Keep-Alive`의 `max` 만큼 처리한다. 정상 요청일 경우에 `while`문에서 `isReachedMax()` 메서드를 호출되면 요청 개수를 카운팅해서 초과했는지 안했는지 반환한다.
* `Keep-Alive`의 `timeout`에 대해 유휴 시간을 갱신하기 위해서 `service()`에서 요청을 처리할때마다 `resetKeepAliveTimeout()`를 호출하였다. 이로써 요청 처리 직후 `Keep-Alive`의 `timeout` 시간이 리셋된다.
* 클라이언트의 여러 요청을 처리하다가 `SocketTimeoutException`이 발생하면, `AbstractHttpProcessor`의 `processException()`메서드로 예외 객체를 넘겨서 로깅을 하고 400번대와 500번대의 http error code에 대한 응답을 보낸다.
* `AbstractProcessor`에서 최종 `SocketState`가 `CLOSED`상태가 되면, `process()`를 호출한 객체 `SocketTaskHandler`가 `SocketWrapperBase`을 `close()`를 호출해서 TCP 소켓 연결 닫기를 수행하도록 했다.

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
            // Response object provides OutputStream object to developer, so it need flush() after processing HTTP API  
            // flush() has system call cost, it needs to remove inefficient action.            // 1. Rapping flush method by custom OutputStream.            // 2. The custom OutputStream declares boolean-isFlushed variable.            // 3. If call rapped flush method, According to isFlushed value(true/false), flush() to be called or not.            recycle();  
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
            state = service(socketWrapper);  
        } catch (Exception e) {  
            processException(e);  
            recycle(); // shouldn't call when upgrading protocol  
        } finally {  
            log.info("Process count: {}", socketWrapper.getKeepAliveCount());  
        }  
        return state;  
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
  
    // Because the developer has the option to handle RuntimeException, RuntimeException propagated by not catching it is considered to be an invalid request from the client and a 400 response is sent.  
    // Unexpected IOException on input/output, 500 response because Exception is a server problem.    private void processException(Exception e) {  
        switch (e) {  
            case IllegalArgumentException illegalArgumentException -> { // wrong input from client  
                sendError(HttpStatus.BAD_REQUEST, e.getMessage());  
            } case SocketTimeoutException socketTimeoutException -> {  
//                SocketTimeoutException exception thrown when valid time expires while being blocked by read() method of SocketInputStream object (write() is not related to setSoTimeout)  
                sendError(HttpStatus.REQUEST_TIMEOUT, e.getMessage());  
            } case SocketException socketException -> {  
                // reference: NioSocketImpl.implRead()  
                //  If call Socket.read() after client close the socket after the client close the socket, occurred a situation that throws SocketException("Connection reset") internally in Socket                //  If call Socket.write() after client close the socket after the client close the socket, occurred a situation that throws SocketException("Socket closed") internally in Socket                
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
}
```
