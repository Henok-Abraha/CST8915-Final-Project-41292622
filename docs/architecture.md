# Best Buy Cloud Architecture

```mermaid
flowchart TD
    Customer[Customer Browser]
    Employee[Employee Browser]

    subgraph Azure["Azure - Mexico Central"]
        LB[Azure Load Balancer]

        subgraph AKS["Azure Kubernetes Service"]
            SF[Store Front - Vue.js]
            SA[Store Admin - Vue.js]
            PS[Product Service - Rust]
            OS[Order Service - Node.js]
            MS[Makeline Service - Go]
            CM[ConfigMap]
            SEC[Kubernetes Secrets]
        end

        SB[Azure Service Bus]
        DB[(Azure Cosmos DB)]
        EH[Azure Event Hubs]
        ASA[Azure Stream Analytics]
        BS[(Azure Blob Storage)]
    end

    Customer --> LB
    LB --> SF
    Employee -->|Port Forward| SA

    SF --> PS
    SF --> OS
    SA --> PS
    SA --> MS

    OS -->|Send Order| SB
    SB -->|Receive Order| MS
    MS -->|Save and Update Orders| DB

    OS -->|Order Submitted Event| EH
    EH --> ASA
    ASA -->|Revenue Results| BS

    CM -.-> OS
    CM -.-> MS
    SEC -.-> OS
    SEC -.-> MS

    GH[GitHub Repositories] --> GA[GitHub Actions]
    GA --> DH[Docker Hub]
    DH --> AKS
    GA -->|Automated Deployment| AKS
```
