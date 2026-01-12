## 1. 병목 지점 개선 해결책 
#### 1. 병목 지점의 해결책

[[Custom WAS 요청 처리 로직에서 병목 지점 분석]]에서 병목 지점 분석 결과, 주요 병목은 **요청 헤더를 문자열 기반으로 파싱하고 저장하는 로직**이였다. 해당 로직이 CPU 실행시간의 약 47%를 차지하는 병목이 발생하고있었다. 

위의 문제를 개선하기 위해서는 다음 2가지 해결책을 필요했다.
* 첫번째로, 요청 헤더 파싱 속도를 높이기 위해서 문자열 기반 파싱이 아니라 **바이트 단위 파싱**이 필요하다.
* 두버째로, **메모리 할당/복사/헤제**를 유발하는 `String` 객체 생성과 저장을 최소한으로 줄이기 위해 **실제 헤더 요소 접근시에만 디코딩**이 필요하다.

#### 2. 해결책을 위한 구현 전략

위의 해결책을 구현하기 위해서는 다음 2가지 기능을 구현해서 해결할수있다.
1. **헤더 전체의 입력 버퍼링**과 **바이트 단위로 파싱**
2. **파싱한 헤더 요소를 인덱스 구간으로 저장**해놓고 **헤더 요소 접근 시점에 디코딩**

예를 들어, HTTP/1.1 요청 헤더 파싱시 request line의 method, request-uri, http version 이나 header field의 name과 value을 **버퍼의 인덱스 구간을 저장**해놓고, 추후 **내부의 요청 처리 객체**나 **외부의 HTTP API 객체**에서 헤더 요소 접근 시점에 디코딩하여 반환할수있다.

HTTP 헤더는 ASCII 기반으로 확장한 ISO-8859-1로 해석되고 8bit (0 ~ 255)으로 표현된다. 그러면 접근하는 헤더 필드의 이름(`String`)의 `char`과  버퍼링된 구간의 `byte`를 ISO-8859-1 범위로 형변환시켜고 일치하는지 확인해서 헤더 필드의 값을 Lazy Decoding해서 반환할수있다.
![](https://i.imgur.com/qOSdxar.png)

허나 해당 로직은 요청을 처리되는 동안에는 **요청 메세지에서 헤더 전체의 버퍼 유지**가 필요하다. 그러면 **헤더의 최대 크기 설정**과 **요청을 처리하는 워커 스레드의 개수**의 곱셈만큼 버퍼가 메모리를 많이 잡아먹는 trade-off**가 있다. **그러나 WAS는수많은 요청을 동시에 처리해야하기 때문에 성능이 더 중요하다.** 따라서 위의 해결책을 수행하기 위해서 아래 내용부터는 코드 레벨에서 설계와 구현을 하였다.

---
## 1.  입력 버퍼링과 바이트 단위 파싱을 위한 객체간의 협력 설계와 구현

요청 처리 성능을 개선시키기 위해 구조를 변경하는 시점이었고 기존에는 **low-level의 공통 인터페이스를 사용하지 않아서** HTTP/1.1 메세지만 처리 가능한 구조였다. 이때, 성능뿐만아니라 **HTTP 버전의 확장성도 개선**시키기 위해 **저수준에서 동작하는 요청 메세지 입력 버퍼와 파서 객체간의 협력 설계와 구현**을 하였다.

#### 1. HTTP 버전에 종속되지 않는 입력 스트림 제공의 필요성

HTTP 요청 본문은 JSON, XML, 바이너리, 멀티파트 등 다양한 포맷이 올수있다. 이 모든 포맷을 처리할수있도록 본문을 그대로 읽을수있는 객체를 제공할필요가있다.

**그런데 자바 개발자는 `java.io.InputStream` 로 읽는 것이 편하다.** 그러므로 WAS 내부적으로 헤더의 파싱을 마친뒤에, HTTP API를 나타내는 클래스에서 개발자가 본문을 읽을때 `InputStream` 으로 제공할필요가있다.
```java
public class LoginHttpApiHandler extends AbstractHttpApiHandler {  
    @Override  
    public void doGet(ExternalRequest request, ExternalResponse response) throws IOException {  
        InputStream in = request.getInputStream();  
        // ...
    }  
}
```

그러면 `InputStream`으로 읽을때, 내부적으로 저수준에서 HTTP 요청 메세지의 파싱을 모두 마쳐서 순차적인 데이터형태로 만들어야한다.

#### 2. HTTP 버전마다 메세지 포맷과 송신 방식의 차이로 인한 파싱 로직의 캡슐화

**그러나 HTTP 버전마다 메세지 포맷과 송신 방식이 상이해서 파싱 로직이 다르다**. 따라서 입력 버퍼링과 파싱을 한번에 묶고 `InputStream`으로 감싸면 해결된다. 

파싱 로직은 `public` 메서드명이 다르므로 파서를 `InputStream`에 주입할수가없다. 따라서 입력 버퍼링의 역할을 인터페이스 `InputBuffer`로 정의하고, 이 구현체에 파싱 로직을 캡슐화하면 인터페이스로 `InputStream`에 주입할수가 있다.
```java
// 실제 입력 버퍼링을 수행하는 객체에 역할 부여  
public interface InputBuffer {  
    // 입력 버퍼링
    int doRead(ByteBuffer buffer) throws IOException;  
   
    // 소켓 주입 (NIO 지원하는 소켓 확장성)
    void init(SocketWrapper<?> socketWrapper);  
  
    // 하나의 연결에서 여러 요청 처리를 위해 버퍼 재활용
    void recycle();  
}
```

`InputBuffer` 구현체 `Http11InputBuffer`에 파싱 로직을 캡슐화하면, 공통으로 주입이 가능하고 내부적으로 입력 버퍼링 `doRead()`과 파싱 `parseHeader()`을 수행할수있다.
```java
// HTTP/1.1 요청 메세지를 입력 버퍼링하고 파싱하는 InputBuffer 구현체
public class Http11InputBuffer implements InputBuffer {  
	private final ByteBuffer buffer;  
	private SocketWrapper<?> socketWrapper; 

    public Http11InputBuffer() {  
	    this.buffer = ByteBuffer.allocate(headerMaxSize);  
		this.buffer.flip();  
    }  

	// 내부 구현이므로 같은 http11 패키지내의 클래스만 호출가능하도록 패키지 전용 접근 제어자로 지정  
	boolean parseHeader(RequestHeader requestHeader) throws IOException {  
	    return parseRequestLine(requestHeader) && parseHeaders(requestHeader);  
	}  
	
	private boolean parseRequestLine(RequestHeader requestHeader) throws IOException {
	
	}
	
	private boolean parseHeaders(RequestHeader requestHeader) throws IOException {
	
	}
  
	@Override  
	public int doRead(ByteBuffer buffer) throws IOException {  
		if (buffer == null) {  
			throw new IllegalArgumentException("buffer is null");  
		}  
		int bufferingLimitSize = buffer.capacity() - buffer.limit();  
		if (bufferingLimitSize <= 0) { // 버퍼 용량 초과하기 이전에 예외 발생  
			throw new BufferOverflowException();  
		}  
		if (this.socketWrapper == null) {  
			throw new IllegalStateException("No socket wrapper is initialized");  
		}  
		int bytesRead = this.socketWrapper.read(buffer.array(), buffer.limit(), bufferingLimitSize);  
		if (bytesRead > 0) {  
			// 읽은 데이터 크기만큼 기존 limit 증가  
			buffer.limit(buffer.limit() + bytesRead);  
		}  
		return bytesRead;  
	}
	
	@Override  
	public void init(SocketWrapper<?> socketWrapper) {  
		if (socketWrapper == null) {  
			log.debug("socketWrapper cannot be null");  
			throw new IllegalArgumentException("socketWrapper cannot be null");  
		}
	    this.socketWrapper = socketWrapper;  
	}  
	  
	@Override  
	public void recycle() {  
	    this.buffer.position(0);  
	    this.buffer.limit(0);  
	}
}
```

#### 3. 파서 캡슐화와 단일 책임 원칙(SRP)을 지키기 위한 콜백 인터페이스

하지만 `InputBuffer` 구현체는 HTTP 요청 메세지의 '**입력 버퍼링**'과 '**파싱**' 2가지 책임을 지게된다. 따라서 단일 책임 원칙(SRP)을 지키기 위해서 파싱 동작 `parseRequestLine()`와 `parseHeaders()` 은 파서에게 위임해야한다.
```java
public class Http11InputBuffer implements InputBuffer {  
    // ...
    private final Http11Parser parser;  // 파서 캡슐화
	private final ByteBuffer buffer;  
	private SocketWrapper<?> socketWrapper; 
	
    public Http11InputBuffer() {  
	    this.buffer = ByteBuffer.allocate(headerMaxSize);  
		this.buffer.flip();  
		this.parser = new Http11Parser(headerMaxSize);
    }  
    
    // 내부 구현이므로 같은 http11 패키지내의 클래스만 호출가능하도록 패키지 전용 접근 제어자로 지정  
	boolean parseHeader(RequestHeader requestHeader) throws IOException {  
	    return parser.parseRequestLine(requestHeader) && parser.parseHeaders(requestHeader);  
	}  
}
```

그러면 파서는 파싱을 하기 위해 `InputBuffer` 구현체로부터 **입력 버퍼링한 데이터를 가져올수있는 메서드**가 필요하다. 그런데 `InputBuffer`의 책임은 입력 버퍼링만 수행하므로 `byte`를 직접적으로 제공하면안된다. 따라서 '**버퍼 채우기**'와 '**버퍼 가져오기**' 메서드를 정의해서 `byte`를 간접적으로 가져올수있다.

HTTP/1.1 메세지는 header만 파싱하면 되고 body는 raw byte 그대로 읽으면되므로, `Http11Parser`에서는 **헤더 버퍼 채우기**'와 '**헤더 버퍼 가져오기**' 메서드를 정의하였다.
```java
public interface HeaderDataSource {  

	boolean fillHeaderBuffer() throws IOException;  

	ByteBuffer getHeaderByteBuffer();  
}  
```

그러면 `InputBuffer` 구현체 `Http11InputBuffer`에서 콜백 인터페이스 `HeaderDataSource`를 구현하면, 파서 객체인`Http11Paser`의 생성자로 자기자신 `this`을 주입할수있다. 
```java
public class Http11InputBuffer implements InputBuffer, Http11Parser.HeaderDataSource {  
    private final ByteBuffer buffer;  
	private final SocketInputBuffer socketInputBuffer;  
	private final Http11Parser parser;
  
    public Http11InputBuffer() {  
	    this.buffer = ByteBuffer.allocate(headerMaxSize);  
		this.buffer.flip();  
		this.socketInputBuffer = new SocketInputBuffer();
		this.parser = new Http11Parser(this, headerMaxSize);
    }  
    
    // 내부 구현이므로 같은 http11 패키지내의 클래스만 호출가능하도록 패키지 전용 접근 제어자로 지정  
	boolean parseHeader(RequestHeader requestHeader) throws IOException {  
	    return parser.parseRequestLine(requestHeader) && parser.parseHeaders(requestHeader);  
	}  
	
	@Override  
	public boolean fillHeaderBuffer() throws IOException {  
	    return this.socketInputBuffer.doRead(buffer) > 0;  
	}  
  
	@Override  
	public ByteBuffer getHeaderByteBuffer() {  
	    return this.getByteBuffer();  
	}
	
	@Override  
	public int doRead(ByteBuffer buffer) throws IOException {  
		 return this.socketInputBuffer.doRead(buffer);
	}
	
	@Override  
	public void init(SocketWrapper<?> socketWrapper) {  
	    this.socketInputBuffer.init(socketWrapper);  
	}  
	  
	@Override  
	public void recycle() {  
	    this.buffer.position(0);  
	    this.buffer.limit(0);  
	}
	
	private static class SocketInputBuffer implements InputBuffer {  
  
	    private SocketWrapper<?> socketWrapper;  
	  
	    @Override  
	    public void init(SocketWrapper<?> socketWrapper) {  
	        if (socketWrapper == null) {  
	            log.debug("socketWrapper cannot be null");  
	            throw new IllegalArgumentException("socketWrapper cannot be null");  
	        }  
	        this.socketWrapper = socketWrapper;
	    }  
	  
	    @Override  
	    public void recycle() {  
	        this.socketWrapper = null;  
	    }  
	  
	    @Override  
	    public int doRead(ByteBuffer buffer) throws IOException { 
	        if (buffer == null) {  
	            throw new IllegalArgumentException("buffer is null");  
	        }  
	        int bufferingLimitSize = buffer.capacity() - buffer.limit();  
	        if (bufferingLimitSize <= 0) { // 버퍼 용량 초과하기 이전에 예외 발생  
	            throw new BufferOverflowException();  
	        }  
	        if (this.socketWrapper == null) {  
	            throw new IllegalStateException("No socket wrapper is initialized");  
	        }  
	        int bytesRead = this.socketWrapper.read(buffer.array(), buffer.limit(), bufferingLimitSize);  
	        if (bytesRead > 0) {  
	            // 읽은 데이터 크기만큼 기존 limit 증가  
	            buffer.limit(buffer.limit() + bytesRead);  
	        }  
	        return bytesRead;  
	    }  
	}
	
	// ...
}
```

또한 `Http11InputBuffer` 구현체의 실제 소켓 읽기 작업을 내부 클래스 `SocketInputBuffer`로 위임해서 책임을 줄였다. 그리고 `parseHeader()`는 WAS 내부의 요청 처리 로직에서만 호출되는 메서드 이므로 패키지 전용 접근 지정자로 설정했다.

이어서 파서에서는 생성자로 주입받은 인터페이스 구현체로 `fillHeaderBuffer`와 `getHeaderByteBuffer`를 호출해서 `byte`단위로 헤더 데이터를 읽어올수있다.
```java
public class Http11Parser {  
	private final HeaderDataSource source;  
	private final int headerMaxSize;  
	  
	public Http11Parser(HeaderDataSource source, int headerMasSize) {  
	    this.source = source;  
	    this.headerMaxSize = headerMasSize;  
	}
	
	private byte getByte() throws IOException {  
	    if (!this.source.getHeaderByteBuffer().hasRemaining() && !this.source.fillHeaderBuffer()) {  
	        return -1;  
	    }  
	    if (this.source.getHeaderByteBuffer().position() > headerMaxSize) {  
	        throw new IllegalStateException("header size exceeded");  
	    }  
	    return this.source.getHeaderByteBuffer().get();  
	}

    // HeaderDataSource 인터페이스는 Http11Parser만을 위한 것이다 라는 뜻
    public interface HeaderDataSource {  
  
        boolean fillHeaderBuffer() throws IOException;  
  
        ByteBuffer getHeaderByteBuffer();  
    }  
}
```

이를 통해 `IputBuffer` 구현체의 내부 구현이 변경되어도 콜백 인터페이스 `HeaderDataSource`의 메서드 구현부만 변경해도되므로 파서 `Http11Parser` 코드는 수정하지 않아도된다.

결론적으로 파서는 캡슐화되고 `IputBuffer` 구현체의 내부 구현이 변경되어도 파서는 영향을 받지 않아 유연성을 확보하고 SPR를 지킬수있게되었다.

#### 4. Low-Level과 High-Level의 통합

HTTP 버전에 따라 내부적으로 저수준(Low-Level)에서 파싱하여, 외부적으로 HTTP API 구현 객체에 고수준(High-Level)의 데이터로 제공할수있어야한다. 이렇게 고수준의 데이터를 제공하기 위해서는 저수준의 처리가 필요하다.

이를 심플하게 구현하기 위해서 요청 처리 내부와 외부를 인터페이스 `InternalRequest`와 `ExternalRequest` 로 구분하고 통합하는 클래스 `RequestFacade`를 정의했다. 
* `InternalRequest`: 내부에 HTTP 버전에 따른 저수준의 요청 메세지를 파싱 하기 위해 필요한 메서드 
* `ExternalRequest`: 외부에 HTTP API 객체에서 개발자가 사용하기 편하도록 고수준의 요청 데이터로 변환해서 제공하기 위한 메서드 
*  `RequestFacade`:  `InternalRequest`와 `ExternalRequest` 두 인터페이스를 모두 구현하여, 복잡한 서브시스템을 통합하기 위한 객체
```java
public interface ExternalRequest {   
    String getMethod();  
    String getRequestURI();  
    String getPath();  
    String getQueryString();  
    String getProtocol();  
    String getHeader(String key);  
    String getContentType();  
    int getContentLength();  
    String getParameter(String key) throws IOException;  
    String getCharacterEncoding();  
    InputStream getInputStream() throws IOException;  
    Part getPart(String partName) throws IOException; 
}

public interface InternalRequest {  
    void setInputBuffer(InputBuffer inputBuffer); // 본문을 파싱을 할때, 저수준의 입력 버퍼링 & 파싱 객체를 고수준의 읽기 객체에 주입
    void recycle(); // 지속 연결에서 요청 객체 재활용
    RequestHeader getRequestHeader(); // 내부의 HTTP 파서에게 요청 헤더 요소 설정 객체를 제공
}
```

 `RequestFacade`에서는 `RequestHeader` 객체를 감싸고 저수준에서는 이 객체를 그대로 접근해서 바이트 단위로 header를 파싱할수있게 하고 고수준에서는 디코딩된 값만 제공하도록했다. 그리고 body도 마찬가지로 고수준에서 접근할때 저수준에서 처리할수있도록 설정하게했다. 
 * `getRequestHeader()`: 저수준에서는 이 객체를 그대로 접근해서 바이트 단위로 header를 파싱할수있도록 `RequestHeader` 객체 제공하는 메서드
 * `setInputBuffer()`:  저수준의 입력과 파싱 객체를 고수준 객체에 주입해서 body를 처리할수있도록 설정하는 메서드
 *  `recycle()`: 지속 연결에서 요청을 처리할때마다 객체를 초기화해서 GC 부하를 최소화
 * `getHeader()`, `getMethod()`, ... : `RequestHeader`의 저수준으로 파싱된 헤더 요소의 디코딩한 값을 고수준에 반환
```java  
public class RequestFacade implements InternalRequest, ExternalRequest {  
    private static final Logger log = LoggerFactory.getLogger(RequestFacade.class);  
  
    private final RequestHeader requestHeader;  
    private InternalInputStream inputStream;  
    private final InputBuffer inputBuffer;  
    private final Multipart multipart;  
    private final HttpReqConfig config;  
    private boolean parametersParsed = false;  
    private boolean multipartParsed = false;  
    private boolean usingInputStream = false;  
  
    public RequestFacade(HttpReqConfig httpReqConfig) {  
        this.requestHeader = new RequestHeader();  
        this.inputBuffer = new InputBuffer();  
        this.multipart = new Multipart();  
        this.config = httpReqConfig;  
    }  
  
    @Override  
    public void setInputBuffer(org.dochi.internal.buffer.InputBuffer inputBuffer) {  
        if (inputBuffer == null) {  
            throw new IllegalArgumentException("internal.InputBuffer is null");  
        }  
        this.inputBuffer.setInputBuffer(inputBuffer);  
    }  
  
    @Override  
    public RequestHeader getRequestHeader() {  
        return requestHeader;  
    }  
  
    @Override  
    public void recycle() {  
        this.requestHeader.recycle();  
        this.inputBuffer.recycle();  
        this.multipart.recycle();  
        this.parametersParsed = false;  
        this.multipartParsed = false;  
        this.usingInputStream = false;  
    }  
  
    @Override  
    public String getMethod() { return requestHeader.method().toString(); }  
  
    @Override  
    public String getRequestURI() { return requestHeader.requestURI().toString(); }  
  
    @Override  
    public String getPath() { return requestHeader.requestPath().toString(); }  
  
    @Override  
    public String getQueryString() {  
        return requestHeader.queryString().toString();  
    }  
  
    @Override  
    public String getProtocol() { return requestHeader.protocol().toString(); }  
  
    @Override  
    public String getHeader(String key) {  
        return requestHeader.headers().getHeader(key);  
    }  
  
    @Override  
    public InputStream getInputStream() {  
        if (usingInputStream) {  
            throw new IllegalStateException("RequestFacade.getInputStream already used");  
        }  
        usingInputStream = true;  
        if (this.inputStream == null) {  
            this.inputStream = new InternalInputStream(this.inputBuffer);  
        }  
        return this.inputStream;  
    }  
  
    // WAS 기본 파라메터 파싱 (lazy loading and parsing)    
    private void parseParameters() throws IOException {  
        // 1. query string 파싱  
        parseHeaderRequestParameters();  
        // 2.content-type에 따라 파싱 (multipart/form-data와 application/x-www-form-urlencoded 기본 파싱)  
        MediaType mediaType = MediaType.parseMediaType(this.getContentType()); // type/subtype 없으면 null 반환  
        if ("application/x-www-form-urlencoded".equalsIgnoreCase(mediaType.getFullType())) {  
            parseBodyRequestParameters(); // header와 body의 request parameter 중복시 body 값으로 덮어씌움  
        } else if ("multipart/form-data".equalsIgnoreCase(mediaType.getFullType())) {  
            // getPart() 메서드 주석에서 로직에서 확인  
            requestHeader.parameters().addParameter(mediaType.getParameterName(), mediaType.getParameterValue()); // boundary  
        }  
        this.parametersParsed = true;  
    }  
    
    @Override  
    public Part getPart(String partName) throws IOException {  
        if (!this.parametersParsed) {  
            parseParameters();  
        }  
        if (!this.multipartParsed) {  
            MultiPartParser parser = new MultiPartParser(new MultipartStream(getInputStream()), config.getRequestHeaderMaxSize(), config.getRequestPayloadMaxSize());  
            parser.parseParts(getParameter("boundary"), multipart);  
            multipartParsed = true;  
        }  
        return multipart.getPart(partName);  
    }  
  
  
    private void parseBodyRequestParameters() throws IOException {  
        int contentLength = this.getContentLength();  
        byte[] buf = new byte[contentLength];  
        int n = 0;  
        InputStream in = getInputStream();  
        while (n < contentLength) {  
            n += in.read(buf, n, contentLength - n);  
        }  
        requestHeader.parameters().addRequestParameters(new String(buf, requestHeader.getCharsetFromContentType()));  
    }  
  
    private void parseHeaderRequestParameters() {  
        if (!requestHeader.queryString().isNull()) {  
            requestHeader.parameters().addRequestParameters(this.getQueryString());  
        }  
    }  
}
```

---
## 2. 헤더 전체 버퍼링에 따른 입력 버퍼링 최대 효율 뽑아내기

기존에는 **헤더 파싱시 각 헤더 요소를 즉각 `String`으로 변환**했었기 때문에 **하나의 버퍼로 헤더와 본문을 반복 입력 버퍼링**하였다. **헤더 요소의 접근 시점에 디코딩** 하기 위해서는 **Header와 Body의 입력 버퍼링에서 다음 기능 사항은 필수적이였다.**
* **Header**는 lazy decoding을 위해 **헤더 전체를 버퍼에 적재 후 요청 처리전까지 유지**가 필요하다. 반면  **Body**는 용량이 크기 때문에 **버퍼링을 반복**해서 전체를 읽어야한다. 
* Header 전체의 입력 버퍼링를 유지하기 위해선 **최소한 header의 최대 크기 이상의 버퍼를 할당**해야한다. 

**그런데 요청 헤더의 크기는 HTTP 매세지에 명시되지않기 때문에 header 버퍼링시 body 부분까지 버퍼링될수있다.** 이때, Header와 Body 버퍼 분리 혹은 통합시에 아래의 문제가 발생했다.

#### 1. Header와 Body 버퍼 분리

* 장점
	* Body 반복 버퍼링시, **버퍼의 읽을 위치**와 **읽을수 있는 최대 위치**의 관리가 수월
* 단점
	![](https://i.imgur.com/WsjRo1O.png)
	* Header 버퍼에 버퍼링된 body 부분을 body 버퍼로 **복사 비용** 발생
	* Header 버퍼의 총 용량에서 버퍼링된 **header를 제외한 남은 용량의 낭비** 발생

#### 2. Header와 Body 버퍼 통합

* 장점
	* **버퍼의 복사 비용 없음**
	* **버퍼의 용량 낭비 없음**
* 단점
	![](https://i.imgur.com/QjcWv1b.png)
	* Header 전체 버퍼링을 유지한채로 body 반복 버퍼링시, header 버퍼링 부분을 제외한 **버퍼의 아직 읽지 않은 위치**와 **버퍼의 읽을수 있는 최대 위치**등의 **변수 관리가 불편**
* 해결
	![](https://i.imgur.com/2fQNZhV.png)
	* `java.nio.ByteBuffer`의 `duplicate()`를 사용하면 내부의 기존 버퍼 `byte[]`를 그대로 참조하면서 **아직 읽지 않은 버퍼 위치**와 **버퍼 읽을수 있는 최대 위치**를 독립적으로 초기화해서 쓸수있도록 `ByteBuffer` 객체를 생성해서 반환한다. 

#### 3. 입력 버퍼링 호출자의 버퍼 역제어를 위한 콜백 인터페이스 

위에서 **Header와 Body 버퍼 통합**시키고 **`ByteBuffer.duplicate()`으로 버퍼의 용량을 최대치로 사용해서 입력을 처리**하는 해결방안을 강구하였다.

그러나 `InputBuffer.doRead(ByteBuffer buffer)` 호출시, `ByteBuffer.duplicate()`으로 반환받은 `ByteBuffer`를 메서드 호출자인 `InputStream`가 사용하는 body 용 버퍼로 설정할수없다.

그러면 `doRead()` 메서드의 매개변수를 버퍼를 설절할수있는 인터페이스로 하고, 호출자가 인터페이스를 구현하면, 호출자의 버퍼를 피호출자에서 설정할수있다. 따라서 애플리케이션 버퍼를 핸들링하는 인터페이스 `ApplicationBufferHandler`를 정의하였다.
```java
// 실제 입출력을 수행하는 객체에서 구현체의 버퍼를 역제어하기 위한 인터페이스  
public interface ApplicationBufferHandler {  
  
    int DEFAULT_BUFFER_SIZE = 8192; // Body 용 버퍼를 설정할때 기본 8kb로 설정  
    ByteBuffer EMPTY_BUFFER = ByteBuffer.allocate(0); // 버퍼 교체를 위한 임시 초기화 버퍼  
  
    // 실제 입출력을 수행하는 객체에서 구현체의 버퍼 설정  
    void setByteBuffer(ByteBuffer buffer);  
  
    // 실제 입출력을 수행하는 객체에서 구현체의 버퍼 가져오기  
    ByteBuffer getByteBuffer();  
}
```

* `setByteBuffer`: 호출자의 버퍼를 피호출자에서 설정하기위한 메서드
* `getByteBuffer`: 호출자의 버퍼에 입력 버퍼링하기위한 메서드
* `EMPTY_BUFFER`:  body 버퍼가 `setByteBuffer`으로 설정 되었는지 구분하기 위한 초기값으로 사용하는 버퍼
* `DEFAULT_BUFFER_SIZE`: `InputBuffer`구현체에서 header와 body 통합 버퍼를 생성할때 body 버퍼의 기본 크기를 참고하기 위한 값

이어서 `ApplicationBufferHandler` 인터페이스를 적용하기 전에, 위에서 HTTP 버전 확장성을 위해 `InputBuffer` 구현체가 `InputStream`에 의해 감싸질려면 **`Closeable` 인터페이스**도 구현해야했다. 그리고 `InputBuffer` 구현체에 `InputStream`의 다음 읽기 메서드의 싱크도 맞춰야한다.
* `read()`
* `read(byte[] b)`
* `read(byte[] b, int off, int len)`

그러면 `InputBuffer` 구현체의 책임이 가중된다. 따라서 `InputBuffer` 클래스를 따로 중간에 두어서 `org.dochi.internal.buffer.InputBuffer` 구현체를 감싸고 `InputStream`의 읽기 메서드의 싱크를 맞추고 `Closeable`를 구현하도록했다. 그리고 이 구현체의 `doRead()`를 호출하기위해 `ApplicationBufferHandler`를 구현해야하고, 저수준에서 헤더 버퍼링을 하고 남은 용량을 본문용 버퍼로 설정할수있게된다.
```java
public class InputBuffer implements ApplicationBufferHandler, Closeable {  
    private org.dochi.internal.buffer.InputBuffer internalInputBuffer;  
    private ByteBuffer buffer; // 시스템 콜 비용을 줄이기 위해서 내부 버퍼 사용  
    private boolean isClosed;  
  
    protected InputBuffer() {  
        this(EMPTY_BUFFER);  
    }  
  
    protected InputBuffer(ByteBuffer buffer) {  
        this.buffer = buffer;  
        this.isClosed = false;  
    }  
  
    // 지연 초기화(lazy init)를 위한 set 메서드
    public void setInputBuffer(org.dochi.internal.buffer.InputBuffer internalInputBuffer) {  
        this.internalInputBuffer = internalInputBuffer;  
    }  
  
    @Override  
    public void setByteBuffer(ByteBuffer buffer) {  
        this.buffer = buffer;  
    }  
  
    @Override  
    public ByteBuffer getByteBuffer() {  
        return this.buffer;  
    }  
  
    public void recycle() {  
        this.isClosed = false;  
        this.buffer = EMPTY_BUFFER;  
    }  
  
    @Override  
    public void close() {  
        this.isClosed = true;  
    }  
  
    private int fill() throws IOException {  
        // 버퍼에 남은 데이터가 없으면, position과 limit을 0으로 설정하고 버퍼링 수행  
        if (!this.buffer.hasRemaining()) { // pos >= limit  
            this.buffer.position(0);  
            this.buffer.limit(0);  
            return internalInputBuffer.doRead(this); // 헤더가 알아서 버퍼 조작  
        }  
        // 버퍼에 아직 읽지 않은 데이터가 있다면 0 반환  
        return 0;  
    }  
  
    private void throwIfClosed() throws IOException {  
        if (isClosed) {  
            throw new IOException("InternalInputStream is closed");  
        }  
    }  
  
    public int read() throws IOException {  
        throwIfClosed();  
        if (fill() < 0) {  
            return -1;  
        }  
        return this.buffer.get() & 0xFF;  
    }  
  
  
    public int read(byte[] b) throws IOException {  
        throwIfClosed();  
        return read(b, 0, b.length);  
    }  
  
    public int read(byte[] b, int off, int len) throws IOException {  
        throwIfClosed();  
        if (b == null) {  
            throw new NullPointerException();  
        }  
        if (off < 0 || len < 0 || off + len > b.length) {  
            throw new IndexOutOfBoundsException();  
        }  
        if (len == 0) {  
            return 0;  
        }  
        if (fill() < 0) {  
            return -1;  
        }  
        int n = Math.min(this.buffer.remaining(), len);  
        this.buffer.get(b, off, n);  
        return n;  
    }  
}
```

이어서 `InputBuffer` 구현체인 `Http11InputBuffer`에서 기존의 `SocketInputBuffer.doRead()`를 호출하기 위해 `ApplicationBufferHandler` 인터페이스도 구현했다. 

그리고 아래는 `Http11InputBuffer`의 버퍼에 따른 로직이다.
* `Http11InputBuffer` 생성자: header의 최대 크기와 body 버퍼의 기본 크기인`DEFAULT_BUFFER_SIZE`의 합으로 버퍼를 할당
* `Http11InputBuffer.doRead(ApplicationBufferHandler)`: 요청 헤더 읽기 및 파싱 이후, 호출자인 `InputBuffer` 클래스에서 body를 읽을때 호출되는 메서드
	1. Body 버퍼가 아직 초기화 되지 않았으면, `ByteBuffer.duplicate()`으로 생성한 버퍼로 설정
	2. Body 버퍼에 읽을 데이터가 없으면 실제 입력 버퍼링을 하는 `SocketInputBuffer`으로 읽기
	3. Body 버퍼에 읽을 데이터가 있으면, 아직 읽지 않은 데이터 크기 반환
```java
public class Http11InputBuffer implements InputBuffer, ApplicationBufferHandler , Http11Parser.HeaderDataSource {  
    private static final Logger log = LoggerFactory.getLogger(Http11InputBuffer.class);  
    private ByteBuffer buffer;  
    private final SocketInputBuffer socketInputBuffer;  
    private final Http11Parser parser;  
  
    public Http11InputBuffer(int headerMaxSize) {  
        this.buffer = ByteBuffer.allocate(headerMaxSize + DEFAULT_BUFFER_SIZE);  
        this.buffer.flip();  
        this.socketInputBuffer = new SocketInputBuffer();  
        this.parser = new Http11Parser(this, headerMaxSize);  
    }  
    
    @Override  
    public int doRead(ApplicationBufferHandler handler) throws IOException {  
  
        // ByteBuffer.duplicate() 만 해도 기존 버퍼를 그대로 참조하면서 아직 읽지 않은 구간을 잘라서 독립적으로 사용 가능  
        // 그렇다면 그대로 가져다가 InputBuffer 클래스에서 recycle(pos = 0, limit = 0) 해도 무관 -> 버퍼의 헤더 부분은 버퍼링 유지  
  
        // handler.getByteBuffer(): ApplicationBufferHandler 구현체의 버퍼를 가져옴(여기서는 body buffer를 뜻)  
        if (handler.getByteBuffer() == EMPTY_BUFFER)  // 아직 구현체의 버퍼 교체가 안되어 있으면  
            handler.setByteBuffer(this.buffer.duplicate()); // 헤더 버퍼링 후 남은 버퍼 용량을 독립적으로 사용할수있도록 설정  
  
        if (!handler.getByteBuffer().hasRemaining()) // Application 버퍼에 읽지 않은 데이터가 없다면  
            return socketInputBuffer.doRead(handler); // 소켓 버퍼에서 Application 버퍼로 버퍼링  
  
        return handler.getByteBuffer().remaining(); // 읽지 않은 데이터 크기 반환  
    }  
    
    @Override  
	public boolean fillHeaderBuffer() throws IOException {  
	    return this.socketInputBuffer.doRead(buffer) > 0;  
	}  
  
	@Override  
	public ByteBuffer getHeaderByteBuffer() {  
	    return this.getByteBuffer();  
	}
    
    private static class SocketInputBuffer implements InputBuffer {  
  
        private SocketWrapper<?> socketWrapper;  
  
        @Override  
        public void init(SocketWrapper<?> socketWrapper) {  
            if (socketWrapper == null) {  
			    log.debug("socketWrapper cannot be null");  
			    throw new IllegalArgumentException("socketWrapper cannot be null");  
			}  
        }   
  
        @Override  
        public void recycle() {  
            this.socketWrapper = null;  
        }  
  
        @Override  
        public int doRead(ApplicationBufferHandler handler) throws IOException { 
            ByteBuffer buffer = handler.getByteBuffer();  
            if (buffer == null) {  
                throw new IllegalArgumentException("buffer is null");  
            }  
            int bufferingLimitSize = buffer.capacity() - buffer.limit();  
            if (bufferingLimitSize <= 0) { // 버퍼 용량 초과하기 이전에 예외 발생  
                throw new BufferOverflowException();  
            }  
            if (this.socketWrapper == null) {  
                throw new IllegalStateException("No socket wrapper is initialized");  
            }  
            int bytesRead = this.socketWrapper.read(buffer.array(), buffer.limit(), bufferingLimitSize);  
            if (bytesRead > 0) {  
                // 읽은 데이터 크기만큼 기존 limit 증가  
                buffer.limit(buffer.limit() + bytesRead);  
            }  
            return bytesRead;  
        }  
    }  

	 // 내부 구현이므로 같은 http11 패키지내의 클래스만 호출가능하도록 패키지 전용 접근 제어자로 지정 
    boolean parseHeader(RequestHeader requestHeader) throws IOException {  
        return parser.parseRequestLine(requestHeader) && parser.parseHeaders(requestHeader);  
    }  
    // ...
}
```

---
## 3. 헤더 요소 접근 시점에 디코딩을 하기 위한 설계와 구현

#### 1. 파서가 바이트 단위로 파싱한 각 헤더 요소 결과를 저장할수있는 구조

파서는 헤더를 바이트 단위로 파싱하면서 **각 요청 헤더 요소와 일치하는 버퍼의 인덱스 구간을 설정**할수있어야했다. 그러므로 파서에게 **모든 요청 헤더 요소를 제공하는 객체**가 필요하고 이를 `RequestHeader`라 했다. 이 객체에서 **바이트 단위의 헤더 요소**를 나타내는 `HeaderBytes` 객체에 접근하도록했다. 
* Request Line의 구성 요소 method, requestPath, queryString 등은 `HeaderBytes`로 표현했다.
* `Headers` 객체는 Request Headers를 나타내며, header field의 배열을 포함하고 name과 value는 `HeaderBytes`로 표현했다. 
```java
public final class RequestHeader {  
    private final HeaderBytes method;  
    private final HeaderBytes requestPath;  
    private final HeaderBytes queryString;  
    private final HeaderBytes uri;  
    private final HeaderBytes protocol;   
    private final Headers headers;  
    private final Parameters parameters;  
  
    public RequestHeader() {  
        this.requestPath = new HeaderBytes();  
        this.queryString = new HeaderBytes();  
        this.method = new HeaderBytes();  
        this.uri = new HeaderBytes();  
        this.protocol = new HeaderBytes();  
        this.headers = new Headers();  
        this.parameters = new Parameters();  
    }  
  
    public HeaderBytes method() { return this.method; }  
  
    public HeaderBytes queryString() { return this.queryString; }  
  
    public HeaderBytes requestPath() { return this.requestPath; }  
  
    public HeaderBytes requestURI() { return this.uri; }  
  
    public HeaderBytes protocol() { return this.protocol; }  
  
    public Headers headers() { return this.headers; }  
  
    public Parameters parameters() { return this.parameters; }  
  
    // ...
}
```

#### 2. 바이트 단위의 헤더 요소를 설정하고 디코딩할수있는 구조

그럼 이제 `HeaderBytes` 객체는 버퍼 참조와 인덱스 구간(오프셋과 길이)로 설정하고 디코딩해서 값을 가져올수있게해야한다. 예를 들어 헤더 필드의 값은 `Content-Type`는 `String`, `Content-Length`은 `int`로 디코딩해서 반환할수있어야한다. 
```java
public class HeaderBytes { 
	private static final Charset DEFAULT_CHARSET;
	private byte[] buffer;  
	private int start = 0;  
	private int end = 0;
	
	public HeaderBytes() {  
	    charset = DEFAULT_CHARSET;  
	}  
	  
	static {  
	    DEFAULT_CHARSET = StandardCharsets.ISO_8859_1;  
	}
  
    public void setBytes(byte[] b, int off, int len) {  
	    this.buffer = b;  
	    this.start = off;  
	    this.end = this.start + len;  
	} 
  
    public String toString() {  
	    if (end - start > 0) {  
	        return new String(buffer, start, end - start, charset);  
	    }  
	    return "";  
	}  
  
	public int toInt() {  
	    int result = 0;  
	    for (int i = start; i < end; i++) {  
	        byte b = buffer[i];  
	        if (b < '0' || b > '9') {  
	            throw new NumberFormatException("Invalid digit at index " + i + ": " + (char) b);  
	        }  
	        result = result * 10 + (b - '0');  
	    }  
	    return result;  
	}  
}
```

그리고 헤더 필드의 값을 가져올려고할때, 이름을 `String`으로 찾아올수있도록해야한다.
```java
public final class RequestHeader {
	// ...
	private final Headers headers;
	
	public String getHeader(String name) {  
		return this.headers.getHeader(name);  
	}  
}
```

그러면 여러 헤더 필드에서 찾는 헤더 필드의 이름이 일치하는지 확인이 필요하다. 그런데 버퍼링된 헤더 필드의 이름은 디코딩 되지 않았으므로 `String`을 `byte`단위로 일치하는지 확인할수있어야한다.
```java
public class Headers {  
    // ...
    private HeaderField[] headers;
    
    public Headers() {  
	    initHeaders(DEFAULT_HEADER_FIELD_COUNT);  
	}  
	  
	public Headers(int length) {  
	    initHeaders(length);  
	}  
	  
	private void initHeaders(int len) {  
	    this.headers = new HeaderField[len];  
	    // 배열의 각 요소 초기화  
	    for (int i = 0; i < this.headers.length; i++) {  
	        this.headers[i] = new HeaderField();  
	    }  
	    this.len = len;  
	}

    public HeaderBytes getValue(String name) {  
        for(int i = 0; i < this.count; i++) {  
            if (this.headers[i].name().equalsIgnoreCase(name)) {  
                return this.headers[i].getValue();  
            }  
        }  
        return null;  
    }  
  
    public String getHeader(String name) {  
        HeaderBytes byteValue = this.getValue(name);  
        return byteValue != null ? byteValue.toString() : null;  
    }  
}
```

HTTP 헤더는 ISO-8859-1로 해석되고 값 범위는 0 ~ 255(0x00 ~ 0xFF)이다. 그런데 `byte`는 -128 ~ 127 범위어서 동등 연산(`==`)시 128~255 범위에서 오류가 생긴다. 따라서 `byte`와 0xFF(255)와 & 연산을 하면 끝의 8비트를 제외한 앞의 24비트는 모두 0이 되므로 0 ~ 255 범위의 `int`로 형변환할수있다. 그리고나서 `char`과 비교하면 `char`은 `int`로  자동 형변환이되서 비교할수있다. 또한 헤더 요소 접근시 대문자도 지원하도록했다.
```java
public class HeaderBytes { 
	public boolean equalsIgnoreCase(String s) {  
	    int len = end - start;  
	    if (buffer == null || s == null || len != s.length()) {  
	        return false;  
	    }  
	    int off = start;  
	    for (int i = 0; i < len; i++) {  
	        int b = buffer[off++] & 0xFF;  
	        char c = s.charAt(i);  
	  
	        // 아스키 알파벳일 때만 비트 연산 적용  
	        // A: 0100 0001  
	        // a: 0110 0001        
	        if (b >= 'A' && b <= 'Z') {  
	            b |= 0x20; // 대문자와 소문자의 차이 0x20 (32)        }  
	        if (c >= 'A' && c <= 'Z') {  
	            c |= 0x20;  
	        }  
	  
	        if (b != c) {  
	            return false;  
	        }  
	    }  
	  
	    return true;  
	}

    // ...
}
```

#### 3. 헤더 요소 중복 접근에 따른 디코딩한 값을 타입별로 캐싱하는 구조

헤더 요소는 '**WAS의 요청 처리 내부**'나 '**개발자가 작성한 HTTP API 객체**에서 두 군데에서 접근될수있다. 만일, 동일한 헤더 요소 접근시마다 디코딩을 하게되면 매번수행해야하므로 성능 저하를 유발한다.

그러므로 **중복 디코딩을 제거하기 위해서 한번 디코딩한 값은 저장**해야한다. 따라서 이를 위해 바이트 단위의 헤더 요소를 설정하고 디코딩 할수있는 책임을 `HeaderBytes` 객체에서 `ByteChunk`으로 위임하고, 이 객체를 `HeaderBytes` 에서 감싸서 **한번 디코딩한 값을 타입별로 캐싱**하도록했다.
```java
public class HeaderBytes {  
    private final ByteChunk byteChunk = new ByteChunk();  
    private int type = 0;  
    private String strValue;  
    private int intValue;  
    private boolean hasIntValue = false;  
  
    public void setBytes(byte[] b, int off, int len) {  
        this.byteChunk.setBytes(b, off, len);  
        this.type = 1;  
    }  
  
    public String toString() {  
        if (this.strValue == null) {  
            this.strValue = this.byteChunk.toString();  
        }  
        return this.strValue;  
    }  
  
    public int toInt() {  
        if (!this.hasIntValue) {  
            this.intValue = this.byteChunk.toInt();  
            this.hasIntValue = true;  
        }  
        return this.intValue;  
    }  
  
    public boolean equalsIgnoreCase(String s) {  
        switch (this.type) {  
            case 1:  
                return this.byteChunk.equalsIgnoreCase(s);  
            case 2:  
                if (this.strValue == null) {  
                    return s == null;  
                }  
                return this.strValue.equalsIgnoreCase(s);  
            default:  
                return false;  
        }  
    }  
    
    // 헤더 요소의 구성은 동일하므로 지속 연결에서 매요청마다 재활용해서 GC 사이클 낮춘다.  
    public void recycle() {  
        this.byteChunk.recycle();  
        this.strValue = null;  
        this.type = 0;  
        this.hasIntValue = false;  
    }  
    
    // ...
}
```
