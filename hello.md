### 핵심 시퀀스 다이어그램 ([[전체 시퀀스 다이어그램🔗 ](https://mermaid.ai/d/497e873b-d965-47fb-9fb6-7c9ed8f1ecb1)](https://mermaid.ai/d/497e873b-d965-47fb-9fb6-7c9ed8f1ecb1))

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

PROC->>Client: send response

end

  

%% 4. Cleanup

PROC->>PROC: recycle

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