

```mermaid
sequenceDiagram

actor Developer

participant WAS as WebAppServer

participant EP as BioEndpoint

participant TP as ThreadPoolExecutor

participant CLI as Client

participant ST as SocketTask

participant PR as Http11Processor

participant AD as InternalAdapter

participant API as HttpApiHandler

  

rect rgb(220, 235, 255)

note over Developer,EP: 1. 서버 시작

Developer->>WAS: new WebAppServer(port) / start()

WAS->>EP: bind(host:port)

EP->>EP: Acceptor 스레드 시작

end

  

rect rgb(220, 255, 230)

note over CLI,TP: 2. 요청 수신 (Acceptor 스레드)

CLI->>EP: TCP connect

EP->>TP: executor.execute(socketTask)

end

  

rect rgb(255, 250, 210)

note over TP,API: 3. 요청 처리 (Worker 스레드)

TP->>ST: doRun()

loop Keep-Alive

ST->>PR: parseHeader(request)

PR->>AD: adapter.service(request, response)

AD->>API: httpApiHandler.service(request, response)

API-->>AD: response 작성

AD-->>PR: commit

PR-->>CLI: HTTP 응답 전송

end

ST->>EP: socketTask 풀 반납

end
```


그림으로 간단한 개요 필요 축