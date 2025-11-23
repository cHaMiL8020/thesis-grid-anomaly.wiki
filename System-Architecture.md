graph LR
    %% Global Styles
    classDef base fill:#f9f9f9,stroke:#333,stroke-width:2px,rx:5,ry:5;
    classDef cluster fill:#eef2f5,stroke:#9aa5b1,stroke-width:2px,stroke-dasharray: 5 5;
    classDef final fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;

    %% Nodes
    subgraph Inputs [Block 1: Data Sources]
        D1[Market Data<br/>Load, Solar, Wind, Price]:::base
        D2[Exogenous Factors<br/>Weather, Calendar, Physics Proxies]:::base
    end

    subgraph Core [Core Processing Engine]
        direction TB
        P1[Block 2: Preprocessing<br/>Alignment, CF Comp, Seasonality]:::base
        L1[Block 3: Learning Layer<br/>Tiny dCeNN + ELM Heads]:::base
        A1[Block 4: Anomaly Detection<br/>Resid. Comp, Bucketed Thresholds]:::base
        
        P1 --> L1
        L1 --> A1
    end

    subgraph Output [Block 5: Decision Support]
        ASP[ASP Reasoning &<br/>Finance Mapping]:::final
    end

    %% Connections
    D1 --> P1
    D2 --> P1
    A1 --> ASP

    %% Styling for the subgraph containers
    style Inputs fill:#fff,stroke:#fff
    style Core fill:#f4f6f8,stroke:#666,stroke-width:2px,rx:10,ry:10
    style Output fill:#fff,stroke:#fff