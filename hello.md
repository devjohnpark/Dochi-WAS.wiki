### 핵심 시퀀스 다이어그램 ([전체 시퀀스 다이어그램🔗](https://mermaid.ai/d/497e873b-d965-47fb-9fb6-7c9ed8f1ecb1))

```mermaid
classDiagram
    direction TB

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
        }
        class BioEndpoint
        class BioSocketWrapper
        class Acceptor
        class AbstractSocketWrapper {
            <<abstract>>
        }
    }

    namespace thread {
        class ThreadPoolExecutor
        class ScalableTaskQueue
        class ForceTaskQueuePolicy
    }

    namespace internal {
        class HttpProtocolHandler
        class AbstractHttpProcessor {
            <<abstract>>
        }
        class Http11Processor
    }

    namespace connector {
        class InternalAdapter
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
            +doGet(req, res)
            +doPost(req, res)
            +doPut(req, res)
            +doDelete(req, res)
        }
    }

    %% bootstrap
    WebAppServer --> Server
    Server --> WebService
    Server --> HttpProtocolHandler

    %% net
    AbstractEndpoint <|-- BioEndpoint
    AbstractSocketWrapper <|-- BioSocketWrapper
    BioEndpoint --> Acceptor
    BioEndpoint --> BioSocketWrapper
    AbstractEndpoint --> ThreadPoolExecutor

    %% thread
    ThreadPoolExecutor --> ScalableTaskQueue
    ThreadPoolExecutor --> ForceTaskQueuePolicy

    %% internal
    HttpProtocolHandler --> AbstractEndpoint
    HttpProtocolHandler --> Http11Processor
    AbstractHttpProcessor <|-- Http11Processor
    Http11Processor --> InternalAdapter

    %% connector
    InternalAdapter --> WebService
    InternalAdapter --> connector_Request
    InternalAdapter --> connector_Response
    connector_Request ..|> ExternalRequest
    connector_Response ..|> ExternalResponse

    %% api
    HttpApiHandler <|.. AbstractHttpApiHandler
    AbstractHttpApiHandler --> ExternalRequest
    AbstractHttpApiHandler --> ExternalResponse
    WebService --> HttpApiHandler
```