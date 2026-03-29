```mermaid
sequenceDiagram

actor Developer
actor Client

participant WAS as WebAppServer
participant Srv as Server
participant WS as WebService
participant HPH as HttpProtocolHandler
participant AEP as AbstractEndpoint
participant ACC as Acceptor
participant TP as ThreadPoolExecutor
participant CH as ConnectionHandler
participant PR as ProcessorRecycler
participant AHP as AbstractHttpProcessor
participant IADP as InternalAdapter
participant API as HttpApiHandler

rect rgb(220, 235, 255)
note over Developer,ACC: 1. Server Startup

Developer->>WAS: start()
WAS->>Srv: start()
Srv->>WS: init/start handlers
Srv->>HPH: init/start protocol handler
HPH->>AEP: bind(host:port) and create executor
AEP->>ACC: start acceptor thread
end

rect rgb(220, 255, 230)
note over Client,TP: 2. Accept Client Connection

Client->>ACC: TCP connect
ACC->>AEP: accept socket
AEP->>TP: submit socket task
end

rect rgb(255, 235, 210)
note over TP,API: 3. Request Processing

TP->>CH: process(socket)
CH->>PR: borrow processor
PR-->>CH: processor
CH->>AHP: process(socket)

loop Keep-Alive
    AHP->>AHP: parse request / decide keep-alive
    AHP->>IADP: service(request, response)
    IADP->>API: dispatch by HTTP method
    API-->>IADP: write response
    IADP-->>AHP: commit
    AHP->>Client: send HTTP response
end

AHP-->>CH: CLOSED / UPGRADING / ...
CH->>PR: release processor
end

rect rgb(255, 215, 215)
note over TP,AEP: 4. Connection Cleanup

TP->>AEP: return socket task
AEP->>AEP: recycle task resources
end

rect rgb(230, 225, 255)
note over Developer,ACC: 5. Server Shutdown

Developer->>WAS: stop()
WAS->>Srv: stop()
Srv->>HPH: stop protocol handler
HPH->>AEP: close acceptor and executor
Srv->>WS: destroy handlers
end
```