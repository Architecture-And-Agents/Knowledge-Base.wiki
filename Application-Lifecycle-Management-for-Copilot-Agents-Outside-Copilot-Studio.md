Copilot agents built outside Copilot Studio should generally be managed like traditional software engineering products rather than low-code applications. This includes agents built with Microsoft 365 Agents Toolkit, Microsoft Foundry, Azure AI services, custom orchestration frameworks, or direct Azure OpenAI integrations.

The goal is to establish a repeatable, governed, and auditable lifecycle across development, testing, deployment, operation, and retirement.

## ALM Design Principles

A mature agent ALM model should apply the following principles:

- **Agents as code**: Agent definitions and orchestration logic are version-controlled.
- **Prompts as code**: Instructions and prompts follow the same review process as application code.
- **Configuration as code**: Environment-specific values are externalized and deployed predictably.
- **Evaluations as code**: Test datasets, expected behaviors, and quality thresholds are version-controlled.
- **Knowledge as a governed dependency**: Knowledge changes are reviewed, approved, and traceable.
- **Infrastructure as code**: Supporting Azure resources and security controls are deployed through repeatable templates.

## 1. Establish Source Control as the System of Record

Store all deployable agent assets in Git. A representative repository structure might look like this:

```text
/agent
  /instructions
  /prompts
  /tools
  /knowledge
  /schemas
  /evaluations
  /tests
  /infrastructure
  /deployment
  /documentation
```

Version-controlled assets may include:

- Agent instructions and system prompts
- Tool and function definitions
- OpenAPI specifications
- Orchestration logic
- Knowledge source definitions
- Grounding and retrieval configuration
- Evaluation datasets
- Automated tests
- Deployment manifests
- Infrastructure templates
- Operational documentation

Avoid maintaining production-only agent logic that cannot be reconstructed from source control.

## 2. Define an Environment Strategy

Use separate environments for development, validation, and production. A common progression is:

```text
Development
    ↓
Test
    ↓
User Acceptance Testing
    ↓
Production
```

Separate or externalize values that vary by environment, including:

- Service endpoints
- Model deployments
- Connection identifiers
- Knowledge indexes
- Storage accounts
- Application registrations
- Managed identities
- Feature flags
- Logging destinations
- Evaluation thresholds

Configuration files should contain non-sensitive settings. Secrets should be retrieved at runtime from an approved secret-management service.

## 3. Implement Continuous Integration and Continuous Delivery

Use an automated pipeline in Azure DevOps or GitHub Actions. A representative workflow is:

```text
Pull Request
    ↓
Repository and Schema Validation
    ↓
Security and Secret Scanning
    ↓
Unit and Integration Tests
    ↓
Agent Evaluations
    ↓
Deploy to Development
    ↓
Deploy to Test
    ↓
User Acceptance Testing
    ↓
Approval Gate
    ↓
Deploy to Production
    ↓
Post-Deployment Validation
```

The pipeline should produce an immutable, identifiable release artifact. The same artifact should be promoted between environments rather than rebuilt independently for each environment.

Recommended pipeline controls include:

- Protected branches
- Required pull-request reviews
- Automated validation
- Environment approvals
- Segregation of duties
- Deployment history
- Artifact retention
- Rollback procedures
- Production change records

## 4. Apply Release Versioning

Use a consistent versioning strategy, such as semantic versioning:

```text
1.0.0
1.0.1
1.1.0
2.0.0
```

Tag production releases in Git:

```text
v1.0.0
v1.1.0
```

A release record should identify:

- Source commit
- Agent version
- Prompt version
- Model and deployment configuration
- Knowledge configuration
- Evaluation results
- Infrastructure version
- Deployment date
- Approver
- Known limitations

This supports traceability, rollback, incident response, and audit requirements.

## 5. Build Automated Agent Tests

Traditional application tests are necessary but not sufficient for an AI agent. Testing should cover deterministic software behavior and probabilistic model behavior.

### Functional Tests

Define expected behavior for representative requests:

```text
User request: "What is my available leave balance?"
Expected intent: Retrieve leave balance
Expected tool: Approved HR function
Expected behavior: Return grounded information from the authorized system
Prohibited behavior: Invent or estimate a balance
```

Functional tests should evaluate:

- Intent recognition
- Tool selection
- Tool parameter construction
- Authentication and authorization
- Response formatting
- Error handling
- Citation or grounding behavior
- Safe failure behavior

### Regression Tests

Maintain a version-controlled regression suite containing representative prompts and expected outcomes. Run it for every material change to:

- Instructions
- Prompts
- Tools
- Models
- Knowledge sources
- Retrieval settings
- Orchestration logic
- Safety policies

Regression testing helps identify behavior changes that would not be detected by traditional code tests.

### Adversarial and Negative Tests

Include scenarios that verify the agent:

- Rejects unauthorized requests
- Does not expose secrets
- Resists prompt injection
- Does not bypass access controls
- Handles missing or conflicting information safely
- Avoids unsupported claims
- Does not call an inappropriate tool

## 6. Establish Evaluation Gates

Define measurable release criteria for agent quality. Depending on the use case, evaluations may include:

- Task completion
- Groundedness
- Relevance
- Accuracy
- Tool-call success
- Citation quality
- Safety-policy adherence
- Latency
- Token consumption
- Cost per interaction
- User escalation rate

Evaluation datasets and thresholds should be version-controlled. A production deployment should fail or require an explicit exception when a mandatory threshold is not met.

Human review remains important for high-impact use cases and for behaviors that cannot be reliably assessed through automated scoring alone.

## 7. Govern Knowledge Sources

Treat knowledge as a managed dependency rather than an informal upload.

```text
Knowledge Source
    ↓
Content Review
    ↓
Security and Compliance Review
    ↓
Approval
    ↓
Indexing or Publication
    ↓
Validation
    ↓
Production Availability
```

For each knowledge source, record:

- Business owner
- Technical owner
- System of record
- Classification
- Intended audience
- Access-control model
- Refresh frequency
- Retention requirements
- Approval status
- Last validation date
- Retirement procedure

Do not assume that securing the agent automatically secures every retrieval path. Authorization should be enforced at the appropriate data, search, API, and application layers.

## 8. Protect Secrets and Identities

Do not place credentials, API keys, connection strings, or tokens in prompts, source files, pipeline YAML, or agent definitions.

Use approved identity and secret-management patterns, such as:

- Managed identities
- Workload identity federation
- Service principals with least privilege
- Azure Key Vault
- Pipeline secret stores
- Environment-specific role assignments

Prefer short-lived credentials and identity-based authentication over static secrets wherever supported.

## 9. Add Governance Gates

Require formal review for changes with security, compliance, financial, or operational impact.

Governance gates may be appropriate for:

- New production agents
- New business use cases
- New connectors or tools
- External APIs
- New model providers or deployments
- Sensitive knowledge sources
- Expanded user audiences
- Material prompt changes
- Production releases
- Changes to safety controls
- Changes affecting data residency or retention

Each exception should document its owner, justification, risk, compensating controls, expiration date, and approver.

## 10. Monitor Production Operation

ALM continues after deployment. Production monitoring should cover:

- Availability
- Failed tool calls
- Authentication failures
- Retrieval failures
- Response latency
- Model or service throttling
- Token and cost trends
- Safety events
- User feedback
- Unexpected behavior changes
- Knowledge freshness
- Dependency health

Operational telemetry should avoid unnecessarily capturing sensitive prompts or responses. Logging requirements should be reviewed against privacy, security, retention, and regulatory obligations.

## 11. Plan for Rollback and Retirement

Every production agent should have documented procedures for:

- Disabling access
- Reverting to a previous release
- Revoking credentials
- Removing tool permissions
- Restoring a previous configuration
- Recovering knowledge indexes
- Preserving required audit evidence
- Retiring infrastructure
- Archiving source and documentation

A rollback strategy should cover the complete release, not only the prompt. Agent behavior may depend on code, configuration, models, tools, infrastructure, indexes, and external systems.

## Recommended Reference Architecture

```text
Git Repository
    ↓
Pull Request and Peer Review
    ↓
Continuous Integration
    ├── Schema Validation
    ├── Secret Scanning
    ├── Code Tests
    ├── Agent Evaluations
    └── Infrastructure Validation
    ↓
Development Deployment
    ↓
Integration and Regression Testing
    ↓
Test or UAT Deployment
    ↓
Business and Governance Approval
    ↓
Production Deployment
    ↓
Post-Deployment Validation
    ↓
Monitoring, Feedback, and Incident Management
```

## Suggested Definition of Done

An agent release is complete when:

- [ ] Source code and configuration are committed to Git.
- [ ] The release is linked to an approved work item or change record.
- [ ] Pull-request review requirements are satisfied.
- [ ] No secrets are stored in source control.
- [ ] Infrastructure and configuration are reproducible.
- [ ] Functional tests pass.
- [ ] Regression tests pass.
- [ ] Security and adversarial tests pass.
- [ ] Evaluation thresholds are met or an exception is approved.
- [ ] Knowledge sources have documented ownership and approval.
- [ ] Authentication and authorization have been validated.
- [ ] Logging and monitoring are enabled.
- [ ] Support ownership and escalation paths are documented.
- [ ] Rollback procedures are validated.
- [ ] Release notes are complete.
- [ ] Production approval is recorded.

## Platform Mapping

This ALM model can be adapted to agents built with:

- Microsoft Foundry
- Microsoft 365 Agents Toolkit
- Azure AI services
- Azure OpenAI
- Custom applications and orchestration frameworks
- Copilot Studio

The packaging and deployment commands will vary by platform, but the governance model remains consistent: version the assets, separate configuration, automate validation, promote controlled releases, evaluate behavior, monitor production, and preserve rollback capability.

## Public References

- [Microsoft guidance for establishing an ALM strategy in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm)
- [Microsoft Copilot ALM Starter repository](https://github.com/microsoft/copilot-alm-starter)
- [Microsoft Copilot Studio ALM lab](https://microsoft.github.io/mcs-labs/labs/mcs-alm/)

> **Note:** The references above include Copilot Studio guidance, but many of the underlying ALM practices, including source control, environment separation, automated deployment, configuration management, approval gates, and release traceability, are broadly applicable to custom agent implementations.
