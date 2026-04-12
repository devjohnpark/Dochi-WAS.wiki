## 목차

- [1. 핵심 시퀀스 다이어그램](#1-핵심-시퀀스-다이어그램)
- [2. 핵심 클래스 다이어그램](#2-핵심-클래스-다이어그램)
- [3. 핵심 클래스 & 인터페이스 역할 설명](#3-핵심-클래스--인터페이스-역할-설명)

---
## 1. 핵심 시퀀스 다이어그램 ([🔗전체 시퀀스 다이어그램](https://mermaid.ai/d/497e873b-d965-47fb-9fb6-7c9ed8f1ecb1))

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


---
## 2. 핵심 클래스 다이어그램 ([🔗전체 클래스 다이어그램](https://mermaid.ai/d/e63932a2-9bf9-47f3-b2d9-5e4ff92f0ccb))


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

---
## 3. 핵심 클래스 & 인터페이스 역할 설명 

| 클래스                      | 설명                                                            |
| ------------------------ | ------------------------------------------------------------- |
| HttpApiHandler           | HTTP API 핸들러 인터페이스 (init, service, destroy)                   |
| AbstractHttpApiHandler   | HTTP 메서드별 분기 처리 추상 클래스                                        |
| DefaultHttpApiHandler    | 정적 리소스 서빙 기본 핸들러                                              |
| Adapter                  | 고수준 HTTP API로 연결하는 인터페이스                                      |
| InternalAdapter          | 저수준 요청/응답 객체를 고수준 객체로 래핑해서 HTTP API를 호출                       |
| RequestFacade            | 고수준 요청 객체의 추상화 (저수준 요청 객체 내장)                                 |
| ResponseFacade           | 고수준 응답 객체의 추상화 (저수준 요청 객체 내장)                                 |
| connector.Request        | 고수준 요청 객체 (RequestFacade 상속과 ExternalRequest 구현)              |
| connector.Response       | 고수준 응답 객체 (ResponseFacade 상속과 ExternalResponse 구현)            |
| ExternalRequest          | 개발자에게 노출되는 HTTP 요청 인터페이스                                      |
| ExternalResponse         | 개발자에게 노출되는 HTTP 응답 인터페이스                                      |
| internal.Request         | 저수준 요청 객체                                                     |
| internal.Response        | 저수준 응답 객체                                                     |
| RequestLifecycle         | 요청 객체에서 구현하는 공통의 입력 버퍼링 및 파싱 객체 주입과 재사용 인터페이스                 |
| ResponseLifecycle        | 응답 객체에서 구현하는 공통의 출력 버퍼링 및 직렬화 객체 주입과 재사용 인터페이스                |
| HttpProcessor            | 독립적인 HTTP 요청 처리 단위 인터페이스                                      |
| AbstractHttpProcessor    | 독립적인 HTTP 요청 처리 및 예외에 따른 응답 공통 로직 추상 클래스                      |
| HttpProtocolHandler      | Endpoint/Adapter/Processor를 조합, HTTP 프로토콜 버전에 따른 요청 처리 객체 핸들링 |
| ConnectionHandler        | 소켓 연결 상태에 따라 요청 핸들링                                           |
| ProcessorRecycler        | Http11Processor를 LIFO 방식으로 풀링하여 재사용                           |
| InputBuffer              | 소켓으로부터 입력 버퍼링을 수행하는 인터페이스                                     |
| ApplicationBufferHandler | 입력 버퍼링 객체가 호출자의 ByteBuffer를 역제어하기 위한 인터페이스                    |
| TmpBufferedOutputStream  | 응답 데이터를 내부 버퍼에 모아 소켓에 일괄 출력 (임시 객체, 추후 리팩토링)                  |
| Http11Processor          | HTTP/1.1 요청 처리 및 Keep-Alive 루프 관리                             |
| Http11InputBuffer        | 헤더 전체 버퍼링 및 바디 버퍼 통합 관리, 파서에 데이터 제공                           |
| Http11Parser             | 바이트 단위로 요청 라인과 헤더 필드 파싱                                       |
| AbstractEndpoint<S>      | 네트워크 단위에서 애플리케이션 처리 단위로 변환해서 실행 (워커 스레드풀, Acceptor 공통 로직 추상화) |
| AbstractSocketWrapper<S> | 소켓 read/write/close 추상화                                       |
| AbstractSocketTask<S>    | 소켓 작업 실행 단위 추상 클래스                                            |
| BioEndpoint              | java.net.ServerSocket 기반 BIO Endpoint 구현체                     |
| BioSocketWrapper         | java.net.Socket 기반 BIO SocketWrapper 구현체                      |
| Acceptor                 | 서버 소켓의 accept 루프 실행                                           |
| ScalableTaskQueue        | 유휴 스레드 여부에 따라 최소 ~ 최대 크기 동적 확장을 유도하는 큐                        |
| ForceTaskQueuePolicy     | 최대 스레드 풀 크기 도달 후 reject된 작업을 큐에 강제 적재하는 핸들러                   |
| WebResourceProvider      | 루트 디렉터리 또는 Embedded JAR에서 정적 리소스 탐색 및 제공                      |
| WebAppServer             | WAS 설정 진입점, 모든 컴포넌트를 조립하고 start/stop 제공                       |
| Server                   | WAS 인스턴스의 구성 요소인 WebService와 HttpProtocolHandler의 라이프사이클 루트   |
| WebService               | 경로별 HttpApiHandler 등록과 라이프사이클 관리                              |
| ShutdownTasksManager     | JVM 종료 시 실행할 Shutdown 작업을 관리하는 싱글톤 객체                         |
| ShutdownTasksProcessor   | Shutdown 작업 목록을 저장하고 순차대로 처리자                                 |
| Lifecycle                | init/start/stop/destroy 상태 전이 인터페이스                           |
| AbstractLifecycle        | 상태 동기화, 라이프사이클 전파, 실패 시 롤백 공통 구현                              |
| LifecycleException       | 라이프사이클 상태 전이 실패 예외                                            |
