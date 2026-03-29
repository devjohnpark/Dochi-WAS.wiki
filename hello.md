```mermaid
sequenceDiagram

actor Client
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
ACC->>AEP: accept socket
AEP->>TP: submit socket task

%% 3. Request Processing
TP->>PROC: process(socket)

loop Keep-Alive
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

Srv->>WS: destroy()
Srv->>HPH: destroy()
HPH->>AEP: unbind resources
```