## HTTP/1.1 Request line 읽기시, 예상치못한 EOF 반환값 발생

#### 1. 발생한 문제의 경로 파악

`SocketInputStream`이 주입된 `BufferedReader`의 `readLine()` 메서드로 HTTP/.1.1 요청 메세지의 첫줄인 request line을 읽었을때 `null`값이 발생했다. 
```java
public HttpRequest(InputStream in) {
	try {
		BufferedReader br = new BufferedReader(new InputStreamReader(in));
		String line = br.readLine();
		if (line == null) {
			throw new IllegalStateException("Request line is null");
		}
		this.requestLine = createRequestLine(line);
	} catch (IOException e) {
		log.error(e.getMessage());
	}
}
```

`null`값이 왜 오는지 대해 Java API에서 유추해보았다. 다음은 `readLine()` 메서드에 대한 Java API 문서를 일부 발췌하였다.
> Reads a line of text. A line is considered to be terminated by reaching the end-of-file (EOF).
> 
> return null if the end of the stream has been reached without reading any character

소켓 버퍼로부터 읽기를 시도 했을때, 소켓의 파일 디스크립터에 EOF가 설정되어서 `BufferedReader`의 `readLine()` 메서드가 `null` 값을 반환하는 것이였다. 내부적으로는 실제 데이터의 입력 작업을 수행하는 `InputStream`에서 EOF를 나타내내는 값인 `-1`을 반환한다.

소켓의 파일 디스크립터에 EOF를 설정하는 것은 소켓 연결을 닫는다는 의미이다. 서버단에서는 아무런 작업을 취하지 않았어서 클라이언트의 소행으로 생각되었다. 그래서 클라이언트가 서버와의 연결 종료를 시도했을수도 있다고 생각하였다. HTTP/1.1은 TCP 위에서 동작하기 때문에, TCP 연결 종료 과정에 대해서 인지하고 분석할 필요가 있었다.

TCP 통신에서 연결 종료는 4-way handshake를 통해 이루어진다. 먼저, 패킷을 캡처해서 분석하기전에 애플리케이션단의 동작과 함께 매칭시켜서 4-way handshake 과정을 정리해보았다. (참고: http://www.tcpipguide.com/free/t_TCPConnectionEstablishmentProcessTheThreeWayHandsh-4.htm)
![](https://i.imgur.com/aSuEci7.png)

다음은 TCP 4-way handshake에서 서버 위주로 정리한 것이다.
1. 클라이언트가 연결을 종료하기 위해서 추상화된 소켓인 `Socket`의 `close()`을 호출하면, OS의 TCP 스택에서 `FIN` 패킷을 전송한다.
2. 서버가 `FIN` 패킷을 수신하면 바로 알았다고 ACK 패킷을 전송한다. 이후, 서버의 TCP 연결 상태는 기존의 `ESTABLISHED`상태에서 애플리케이션이 사용하던 소켓을 닫는것을 기다리는 `CLOSE-WAIT`로 전환된다.
3. OS가 소켓을 통해 더이상 입력을 할수 없단 것을 나타내기 위해 EOF 상태를 설정한다.
4. 이후, 서버 애플리케이션이 소켓 버퍼(TCP 버퍼)의 데이터를 읽기위해서 `Socket.read()`을 호출했을때, EOF를 나타내는 값을 반환한다. (소켓 버퍼에 아직 읽지 않은 데이터가 남아 있으면 EOF 상태를 반환되지 않는다.) 이를 통해, 애플리케이션 단에서 클라이언트가 서버와의 연결 종료를 원한다는 것을 알수 있다. 
5. 이어서 애플리케이션에서 `Socket.close()` 메서드를 호출하면, 시스템 콜을 통해 TCP 연결 종료 절차를 시작하고 `FIN` 패킷을 전송한다. 이렇게 서버에서 소켓을 닫을 준비를 마쳤다고 알리기 위해서 `FIN` 패킷을 클라이언트에게 보내는 것이다. 이 시점에 서버의 TCP 상태는 클라이언트에게 마지막 `ACK` 패킷을 기다리는 `LAST-ACK`로 전환된다.
6. 서버는 클라이언트로부터 `ACK` 패킷을 수신한 후에야 소켓을 완전히 닫는다. 이때, 서버의 TCP 상태는 `CLOSED`로 전환되어서 소켓의 파일 디스크립터가 참조하는 I/O 자원인, 파일 시스템을 관리하는데 사용하는 데이터 구조가 할당된 커널 영역의 메모리가 해제된다.

실제로 WireShark를 통해 패킷을 캡처해서 `Socket.close()` 메서드가 호출 직후 서버에서 FIN 패킷이 전송되었다는 것을 알수 있었다. 

클라이언트에서 살펴볼 주요 TCP 연결 상태는 `TIME_WAIT` 이다. 서버가 `FIN`을 보내기 전에 `ACK` 패킷을 보냈지만, `ACK` 패킷이 `FIN` 패킷보다 늦게 도착할 경우가 발생할수 있다. 인터넷 망은 여러 노드로 구성되며 라우팅 알고리즘으로 패킷이 이동한다. 각 노드는 네트워크 장비이며, 라우터, 스위치 등의 네트워크의 지연 문제로 `ACK` 패킷이 서버에 도달하는 데 `FIN` 패킷보다 시간이 더 걸릴 수 있다. 그러면 클라이언트는 `FIN` 패킷을 수신해서 연결을 닫을수 있다. 클라이언트가 연결을 이미 닫으면 서버가 보낸 `ACK` 패킷을 영영 못받게 된다. 그러므로 TCP는 신뢰성을 보장하기 때문에 서버에서 `FIN` 패킷을 재전송 할수 있다. 그래서 클라이언트가 서버로부터 FIN 패킷을 받아도 혹시나 아직 도착하지 않은 ACK 패킷 기다리기위해 일정 시간(`TIME_WAIT`) 동안 소켓을 닫지 않는 것이다.

#### 2. 애플리케이션에서의 로깅과 TCP 패킷 캡처로 검증: 클라이언트의 연결 끊기

Keep-Alive 기능을 적용했을때, 서버에서 클라이언트로부터 FIN 패킷 받아서 request line이 `null`값이 읽힌 후, **10초** 뒤에 소켓을 닫도록 하고자 하였다.

다음 코드는 `HttpRequest`에서 request line이 `null`값이면 로깅을 하고 10초 뒤에 `IllegalStateException` 예외를 던져서 `RequestHandler`에서 소켓을 닫도록한 것이다.
```java
public HttpRequest(InputStream in) {
	try {
		BufferedReader br = new BufferedReader(new InputStreamReader(in));
		String line = br.readLine();
		if (line == null) {
			log.debug("RequestLine: {}", requestLine);
			try {  
				Thread.sleep(10000); // 10 second
			} catch (InterruptedException e) {  
				throw new RuntimeException(e);  
			}  
			throw new IllegalStateException("Request line is null");
		}
		this.requestLine = createRequestLine(line);
	} catch (IOException e) {
		log.error(e.getMessage());
	}
}
```

애플리케이션단에서는 로그을 통해 13:20:17에 `RequestLine: null`값을 읽었ㄱ, 13:20:27에 `RequestHandler`에서 `Socket.close()`가 호출 되었단것을 알수있다.
```bash
2024-12-20 13:20:17.805 [Thread-1] DEBUG org.dochi.http.request.HttpRequest - RequestLine: null
2024-12-20 13:20:27.816 [Thread-1] DEBUG org.dochi.webserver.RequestHandler - Call: Socket.close()
```

다음은 WireShark를 사용한 패킷 캡처를 결과이다. Server(port: 8080)는 Client(port: 55736)로부터 FIN 패킷을 받자마자 `ACK` 패킷을 보내고나서 **10초 뒤**에 클라이언트에게 `FIN` 패킷을 보내는 것을 확인하였다.  (`/server/resource/.../Webserver  socket read - unexpected EOF`)

**13:20:17**
* Client -> `FIN` -> Server
* Server -> `ACK` -> Client
![](https://i.imgur.com/5Zw4KyO.png)

**13:20:27**
* Server -> `FIN` -> Client
![](https://i.imgur.com/fhIjnep.png)


#### 3. 비교 검증: 서버에서 먼저 연결 끊기

다음은 서버가 클라이언트보다 먼저 TCP 연결을 끊도록 유도 하기위해서 `Connection: keep-alive`은 활성화하고 헤더에 `timout` 값을 설정하지 않았다. 그러면 브라우저는 자체적으로 지정된 시간이나 최대 무기한으로 지속 연결을 유지할것이기 때문에, 서버에서 클라이언트의 요청 처리 직후 즉각 연결을 끊도록 유도할수 있다.
```bash
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 123
Connection: keep-alive
```

결과적으로 클라이언트 요청에 대한 응답을 보내고 서버가 먼저 TCP 연결을 끊도록 시도했다. 이는 클라이언트의 요청에 대해 응답 이후에 클라이언트가 연결을 끊는 요청을 보내지 않아서 한번더 `read()`메서드를 호출되지않게된다. 따라서 한번더 request line을 읽어들이지 않아서 `null`값 또한 발생하지 않았다.
![](https://i.imgur.com/th1JKyn.png)

#### 4. 결론:  request line을 읽을때 소켓의 파일 디스크립터가 EOF 상태이면, 소켓 닫기

결국, request line이 `null` 일때는 서버에서 클라이언트가 연결을 끊는다는 요청을 받아들이고 소켓을 닫아주면 되는 것이다. 

그러므로 HTTP/1.1 요청을 처리하는 `Http11RequestProcessor` 클래스에 웹서버의 TCP 연결 상태가 `CLOSE-WAIT` 상태인지 확인하는 `isEOFOnCloseWait(String requestLine)` 메서드를 작성했다.
```java
public class Http11RequestProcessor extends AbstractHttpRequestProcessor {
    @Override
    public boolean isProcessHeader(MessageSizeMonitor sizeMonitor) throws IOException, HttpStatusException {
        return processRequestLine(sizeMonitor) && processHeaders(sizeMonitor);
    }

    private boolean processRequestLine(MessageSizeMonitor sizeMonitor) throws IOException, HttpStatusException {
        String requestLine = requestStream.readLineString(sizeMonitor);
        if (isEOFOnCloseWait(requestLine)) {
            return false;
        }
        // Process request line further...
    }
}
```

이로써 전달받은 request line이 `null`값이면, `isPrepareHeader()` 메서드는 `false`를 반환하여, 해당 메서드를 호출하는 `Http11Processor.service()`에서 소켓의 상태를 `CLOSED` 로 지정해서 반환하도록 했다. 
```java
public class Http11Processor extends AbstractHttpProcessor {
	protected SocketState service(SocketWrapper socketWrapper, HttpApiMapper httpApiMapper) {  
	    SocketState state = OPEN;  
	    int processCount = 0;  
	    try {  
	        while (state == OPEN) {  
	            if (!request.isPrepareHeader()) {    
	                state = CLOSED;  
	                break;  
	            } else if (isUpgradeRequest(socketWrapper)) {  
	                state = UPGRADING;  
	            } else if (!shouldContinue(socketWrapper)) {  
	                state = CLOSED;  
	            } 
httpApiMapper.getHttpApiHandler(request.getPath()).service(request, response); 
				response.flush();  
				processCount++;  
				recycle(); 
	        }  
	    } catch (Exception e) {  
	        processException(e);  
	        safeRecycle();  
	        state = CLOSED;  
	    }  
	    log.debug("Processed keep-alive requests count: {}", processCount);  
	    return state;  
	}
}
```

`service()` 내에서 소켓 상태를 초기화부터 변경 확정까지 지역변수로 다룬다면, 메서드 호출자는 소켓 상태 변경에 대한 무결성이 보장될수 있다. 그러면 HTTP 요청을 처리하는 메서드 `Http11Processor.service()`를 호출하는 객체에서 반환받은 소켓 상태가 `CLOSED`이면 소켓을 닫으면 된다.



