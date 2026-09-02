## Overview

Application Lifecycle Management (ALM) is the set of processes, people, and tools that govern a solution from its initial idea through development, testing, deployment, and ongoing maintenance, until it is eventually decommissioned. In Power Platform it is realised through four mechanisms working together: separate environments for each stage of the lifecycle, solutions as the container that moves components between them, source control as the single point of truth for what has been built, and automated deployment through pipelines or a CI/CD platform. Microsoft's guidance is that a healthy practice requires a minimum of three environments — development, test, and production — with all customization performed in development and only managed solutions deployed downstream.

ALM matters more in a low-code setting than it does in traditional development, precisely because the platform makes it so easy to skip. Anyone with the right licence can edit a live app or flow in place, and nothing about the authoring experience objects. Without a lifecycle in place, changes are made directly against production, there is no artifact to roll back to, no record of what changed or who changed it, and no environment in which a deployment can be rehearsed before it affects users. The discipline that closes this gap is largely structural rather than procedural: work in the context of a solution with a custom publisher and prefix, hold environment-specific values in environment variables, use connection references so connections are rewired at deployment rather than by hand, and export as managed to anything that is not a development environment.

The same discipline applies directly to architecting agents across the Microsoft ecosystem. Copilot Studio is built on the Power Platform foundation, so agents are solution components: they are developed in a sandbox environment, packaged into a solution alongside the flows, tables, and connectors they depend on, and promoted through test to production using the same pipelines, Azure DevOps, or GitHub Actions tooling used for apps. Agents also raise the stakes. Their behaviour is non-deterministic, they carry knowledge sources and actions that reach into other systems, and autonomous agents act without a user in the loop — so a test environment is not a formality but the only place that behaviour can be evaluated safely. A small number of Copilot Studio settings are not solution-aware and will not travel with the solution, including Application Insights configuration, manual authentication settings, Direct Line and web channel security, deployed channels, and sharing. These require explicit post-deployment steps in the target environment and should be recorded as part of the release, not rediscovered after go-live.

## References

[Overview of ALM with Microsoft Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/alm/)  
[Application lifecycle management (ALM) basics with Microsoft Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/alm/basics-alm)  
[ALM environment strategy considerations | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/alm/environment-strategy-alm)  
[Overview of pipelines in Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/alm/pipelines)  
[Establish an Application Lifecycle Management (ALM) strategy | Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm)  
[Create and manage custom solutions | Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview)  

## The Deployment Lifecycle

```mermaid
flowchart TD
    %% =========================
    %% Legend (Boxes)
    %% =========================
    subgraph L[Legend]
      direction LR
      L1["Development"]
      L2["Testing"]
      L3["Production
      (Managed deployment)"]
      L4[Failure / Defect loop]
      L5{Decision / Gate}
    end

    %% Invisible links: place every legend node on the single rank
    %% directly above node A, so the legend reads as one horizontal row
    L1 ~~~ A
    L2 ~~~ A
    L3 ~~~ A
    L4 ~~~ A
    L5 ~~~ A

    A["Development -
    Unmanaged / Working Solution"] -->|Export Managed Solution| B["Testing -
    Managed Solution Import"]

    B --> C{User Acceptance Testing Passed?}

    C -- No --> D[Log Defects / Feedback Create Work Items]
    D --> E["Fix & Enhance in Dev
    (Unmanaged Changes)"]
    E -->|Rebuild Managed| A

    C -- Yes --> F["Import Managed Solution into Production 
    (Change Request)"]

    F --> G[Post-Deployment Validation
    & Monitoring]
    G --> H{Issue Found in Prod?}

    H -- Yes --> D
    H -- No --> I[Close Change Request
    Document & Communicate]


    %% =========================
    %% Class definitions
    %% =========================
    classDef dev  fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1;
    classDef test fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#6D4C41;
    classDef prod fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef fail fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    classDef gate fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#4A148C;

    %% =========================
    %% Apply classes to diagram nodes
    %% =========================
    class A,E dev;
    class B test;
    class G,H,J prod;
    class D fail;
    class C,I gate;

    %% =========================
    %% Apply classes to legend nodes
    %% =========================
    class L1 dev;
    class L2 test;
    class L3 prod;
    class L4 fail;
    class L5 gate;

    %% Style the legend container (optional)
    style L fill:#FFFFFF,stroke:#BDBDBD,stroke-width:1px,color:#424242
```