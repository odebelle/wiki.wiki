Welcome to the wiki wiki!

``` plantuml
    @startuml
        !theme cerulean-outline
        start
            :ISA_ESB_OutboundLoadHeaderExport;
            :OutboundDownloadMapResult;
        stop
    @enduml
``` 

``` mermaid
sequenceDiagram
    autonumber
    participant B as Broker
    participant C as Consumer
    participant A as API DownloadPurchaseOrder
    loop Every PurchaseOrderHeaderV2 available
    B-->+C: Consume
    C-->C: apply filter
    C-->>B: publish ASN collection from PO
    Note over C: Mapping begin
    C-->C: Map    
    C-->>A: Send DownloadPurchaseOrder!
    Note over C: Mapping finished
    C-->-B: Ack message!
    end
``` 