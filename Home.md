## Dochi WAS

- [[Overview]]
- [[How to use?]] 
- [[Sequence & Class Diagram]]

---

## 핵심 문제 해결

### 1. 요청 처리 성능 개선
* [[1. 부하 테스트 환경과 통과 기준 설정]]
* [[2. 성능 분석과 개선 방향]]

### 2. 스레드 풀과 I/O 모델 개선
* [[1. 스레드 풀 증가 실험 기반 확장 스레드 풀 구현]]
* [[2. 지속 연결 설정값 감소 실험으로 요청량 분산]]
* [[3. Blocking 병목 해소]]
* [[4. Virtual Thread 도입 후 성능 비교와 한계]]

### 3. HTTP 요청 처리 로직 개선
* [[1. 요청 처리 로직의 병목 분석]]
* [[2. 요청 처리 로직의 병목 개선]]
* [[3. 요청 처리 로직의 병목 개선 후 성능 비교]]
* [[4. HTTP 버전 확장성 설계 및 구현]]
* [[5. HTTP 입력 버퍼링 최적화와 역제어]]

### 4. TCP 연결과 해제 비용 줄이기

* [[1. Keep Alive 구현]]
* [[2. Keep Alive 구현 전후 성능 테스트 비교]]

### 5. HTTP부터 TCP까지 문제 해결

* [[1. Request line 읽기시 예상치 못한 EOF]]
* [[2. 서버가 응답을 보내기 전에 연결 종료]]

---

## 핵심 시퀀스 & 클래스 다이어그램

**전체 시퀀스 & 클래스 다이어그램**: [[[Sequence & Class Diagram](https://github.com/devjohnpark/Dochi-WAS/wiki/Home/Sequence%20&%20Class%20Diagram)]]

### 핵심 시퀀스 다이어그램

```mermaid
sequenceDiagram

  

  

actor Developer

  

  

participant WAS as WebAppServer

  

participant Srv as Server

  

participant WS as WebService

  

participant HPH as HttpProtocolHandler

  

participant AEP as AbstractEndpoint

  

participant ACC as Acceptor

  

participant TP as ThreadPoolExecutor

  

participant PROC as AbstractHttpProcessor

  

participant ADP as InternalAdapter

  

participant API as HttpApiHandler

  

actor Client

  

  

%% 1. Startup

  

Developer->>WAS: start()

  

WAS->>Srv: start()

  

Srv->>WS: init() → HTTP APIs

  

Srv->>HPH: init() → Endpoint

  

HPH->>AEP: bind & configure

  

AEP->>ACC: start() → acceptor

  

AEP->>TP: start() → executor

  

  

%% 2. Accept

  

Client->>ACC: TCP connect

  

ACC->>AEP: socket

  

AEP->>TP: submit task

  

  

%% 3. Request Processing

  

TP->>PROC: process(socket)

  

  

loop Persistent Connection

  

PROC->>PROC: parse request

  

PROC->>ADP: service(request, response)

  

  

ADP->>API: dispatch

  

API-->>ADP: result

  

  

ADP-->>PROC: commit

  

PROC->>PROC: serialize response

  

PROC->>Client: send response

  

PROC->>PROC: recycle

  

end

  

  

%% 4. Close

  

PROC->>Client: close

  

  

%% 5. Shutdown

  

Developer->>WAS: stop()

  

WAS->>Srv: stop()

  

  

Srv->>HPH: stop()

  

HPH->>AEP: stop()

  

AEP->>ACC: close acceptor

  

AEP->>TP: shutdown executor

  

  

Srv->>WS: destroy() → HTTP APIs

  

Srv->>HPH: destroy()

  

HPH->>AEP: unbind resources
```

### 핵심 클래스 다이어그램 


```mermaid
classDiagram

direction TB

  

namespace lifecycle {

class Lifecycle {

<<interface>>

+init()

+start()

+stop()

+destroy()

}

  

class AbstractLifecycle {

<<abstract>>

-state

-lifecycles

#initInternal()*

#startInternal()*

#stopInternal()*

#destroyInternal()*

}

}

  

namespace bootstrap {

class WebAppServer {

+start()

+stop()

}

  

class Server

  

class WebService {

+addService(path, handler) WebService

}

}

  

namespace net {

class AbstractEndpoint {

<<abstract>>

#int port

#String hostName

#Executor executor

#Deque~AbstractSocketTask~ socketTaskPool

+setHandler(Handler)

#bind()*

#createSocketTask(AbstractSocketWrapper)* AbstractSocketTask

}

  

class BioEndpoint

  

class Acceptor

  

class AbstractSocketWrapper {

<<abstract>>

+read()

+write()

+close()

}

  

class BioSocketWrapper

  

class AbstractSocketTask {

<<abstract>>

+reset(AbstractSocketWrapper)

+run()

}

  

class BioSocketTask

}

  

namespace internal {

class HttpProtocolHandler

  

class AbstractHttpProcessor {

<<abstract>>

#Request request

#Response response

#Adapter adapter

+process(AbstractSocketWrapper) SocketState

}

  

class Http11Processor {

+service(AbstractSocketWrapper) SocketState

+recycle()

}

  

class internal_Request["internal.Request"]

class internal_Response["internal.Response"]

}

  

namespace connector {

class Adapter {

<<interface>>

+service(internal.Request, internal.Response)

}

  

class InternalAdapter {

-ensureRequestFacade(internal.Request)

-ensureResponseFacade(internal.Response)

}

  

class connector_Request["connector.Request"]

class connector_Response["connector.Response"]

}

  

namespace external {

class ExternalRequest {

<<interface>>

}

  

class ExternalResponse {

<<interface>>

}

}

  

namespace api_handler {

class HttpApiHandler {

<<interface>>

+init(WebServiceConfig)

+service(ExternalRequest, ExternalResponse)

+destroy()

}

  

class AbstractHttpApiHandler {

<<abstract>>

#doGet(req, res)

#doPost(req, res)

#doPut(req, res)

#doPatch(req, res)

#doDelete(req, res)

}

}

  

%% lifecycle

Lifecycle <|.. AbstractLifecycle

AbstractLifecycle <|-- Server

AbstractLifecycle <|-- WebService

AbstractLifecycle <|-- HttpProtocolHandler

AbstractLifecycle <|-- AbstractEndpoint

  

%% bootstrap

WebAppServer --> Server : creates & starts

Server --> WebService : manages lifecycle

Server --> HttpProtocolHandler : manages lifecycle

  

%% net

AbstractEndpoint <|-- BioEndpoint

AbstractSocketWrapper <|-- BioSocketWrapper

AbstractSocketTask <|-- BioSocketTask

  

BioEndpoint --> Acceptor : creates & runs

BioEndpoint --> BioSocketWrapper : wraps socket

BioEndpoint --> BioSocketTask : creates

  

AbstractSocketTask --> AbstractSocketWrapper : uses

  

%% internal

HttpProtocolHandler --> AbstractEndpoint : owns & manages lifecycle

AbstractHttpProcessor <|-- Http11Processor

Http11Processor --> InternalAdapter : delegates service

AbstractHttpProcessor --> internal_Request

AbstractHttpProcessor --> internal_Response

AbstractHttpProcessor --> AbstractSocketWrapper : reads/writes

  

%% connector

Adapter <|.. InternalAdapter

InternalAdapter --> WebService : routes by path

  

%% 핵심 계층 연결

InternalAdapter --> connector_Request : ensures facade

InternalAdapter --> connector_Response : ensures facade

  

%% external 연결

connector_Request ..|> ExternalRequest

connector_Response ..|> ExternalResponse

  

%% api

HttpApiHandler <|.. AbstractHttpApiHandler

WebService --> HttpApiHandler : dispatches
```
