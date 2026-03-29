```mermaid
sequenceDiagram

actor Client
participant Acceptor
participant ThreadPool
participant Processor
participant Adapter
participant API

%% 1. Connection
Client->>Acceptor: TCP Connect
Acceptor->>ThreadPool: submit(socketTask)

%% 2. Request Processing
ThreadPool->>Processor: process(socket)

loop Keep-Alive
    Processor->>Processor: parse HTTP request
    Processor->>Adapter: service(request, response)
    Adapter->>API: dispatch (GET/POST/...)
    API-->>Adapter: return response
    Adapter-->>Processor: commit response
    Processor->>Client: send HTTP response
end

%% 3. Connection Close
Processor->>Processor: recycle resources
Processor->>Client: close connection
```