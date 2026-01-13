# Turner Works Telegram Bot Ecosystem

Multi-agent architecture with iterative growth loops for automated workflows.

## System Architecture

```mermaid
flowchart TB
    %% STYLING
    classDef userStyle fill:#22c55e,stroke:#16a34a,stroke-width:3px,color:#fff
    classDef botStyle fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    classDef backendStyle fill:#f97316,stroke:#ea580c,stroke-width:2px,color:#fff
    classDef iterStyle fill:#a855f7,stroke:#9333ea,stroke-width:2px,color:#fff
    classDef hubStyle fill:#06b6d4,stroke:#0891b2,stroke-width:3px,color:#fff

    %% USER ZONE
    subgraph USER["USER ZONE"]
        LOZ(("Loz Turner<br/>Android Device"))
    end

    %% TELEGRAM ECOSYSTEM
    subgraph TELEGRAM["TELEGRAM ECOSYSTEM"]
        subgraph HUB["Turner Works Bot Hub Group"]
            LMBOT["LM Studio Bot<br/>@LozLiveChat_bot"]
            AGENTBOT["Agent Bot<br/>@TurnerWorksAgent_bot"]
            ORCHBOT["Orchestrator Bot<br/>@TurnerOrchestrator_bot"]
        end
    end

    %% BACKEND INFRASTRUCTURE
    subgraph BACKEND["BACKEND INFRASTRUCTURE"]
        PYTHON["Python Runtime<br/>Colab / Local"]
        LMAPI["LM Studio API<br/>localhost:1234"]
        GMAIL["Gmail SMTP<br/>Email Integration"]
    end

    %% ITERATIVE GROWTH LOOP
    subgraph ITERATION["ITERATIVE GROWTH LOOP"]
        STATE[("System State<br/>Memory + Context")]
        ANALYZE["Analyze<br/>Patterns + Learning"]
        EXPAND["Expand<br/>New Capabilities"]
        DEPLOY["Deploy<br/>Update Bots"]
    end

    %% CONNECTIONS - User to System
    LOZ -->|"Direct Message"| AGENTBOT
    LOZ -->|"Commands /start"| LMBOT
    LOZ -->|"Orchestrate"| ORCHBOT

    %% Bot Interconnections
    AGENTBOT <-->|"Route Messages"| LMBOT
    AGENTBOT <-->|"Coordinate"| ORCHBOT
    LMBOT <-->|"AI Requests"| ORCHBOT

    %% Backend Connections
    LMBOT -->|"API Calls"| LMAPI
    AGENTBOT -->|"Send Emails"| GMAIL
    PYTHON -->|"Hosts All Bots"| HUB
    LMAPI -->|"LLM Responses"| PYTHON

    %% Iteration Loop Flow
    HUB -->|"Log Activity"| STATE
    STATE -->|"Feed Data"| ANALYZE
    ANALYZE -->|"Generate"| EXPAND
    EXPAND -->|"Push Updates"| DEPLOY
    DEPLOY -->|"Enhance"| HUB

    %% Growth Feedback
    DEPLOY -.->|"Run N+1"| STATE

    %% Apply Styles
    class LOZ userStyle
    class LMBOT,AGENTBOT,ORCHBOT botStyle
    class PYTHON,LMAPI,GMAIL backendStyle
    class STATE,ANALYZE,EXPAND,DEPLOY iterStyle
    class HUB hubStyle
```

## Components

### Telegram Bots
- **LM Studio Bot** (@LozLiveChat_bot) - AI conversations via local LLM
- **Agent Bot** (@TurnerWorksAgent_bot) - Message routing and automation
- **Orchestrator Bot** (@TurnerOrchestrator_bot) - System coordination

### Backend
- Python runtime (Google Colab or local)
- LM Studio API for unlimited LLM calls
- Gmail SMTP for email integration

### Iterative Growth
The system captures all activity, analyzes patterns, and deploys enhancements with each run cycle (N+1).
