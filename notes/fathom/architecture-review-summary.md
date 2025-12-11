# Tax Clever/AWS/RevStar Architecture Review Summary
**Meeting Date:** December 11  
**Duration:** 52 minutes  
**Recording:** https://fathom.video/share/ck3fhEgoQMdufjExKZovTpViYzQXm3x2

---

## Executive Summary

This document summarizes the architecture review meeting for a Proof of Concept (POC) engagement between TaxClever and RevStar Consulting, funded through AWS POC funding program. The project aims to build an automated transaction categorization system using AWS Bedrock and AgentCore, with a focus on creating a scalable foundation that TaxClever can build upon.

**Key Metrics:**
- **Timeline:** 5 weeks
- **Cost:** $23,000 (fully covered by AWS POC funding - $0 net investment for TaxClever)
- **Start Date:** Early January 2025
- **Technical Lead:** Greg Black (RevStar Consulting)

---

## Project Goals

### Primary Objectives
1. **Automate Transaction Categorization:** Accurately classify bank transactions into categories using AI/ML
2. **Dynamic Categorization:** Support adding and updating categories dynamically
3. **Self-Learning Engine:** Continuous improvement based on user corrections and new categories
4. **API Integration:** Build REST API endpoint that TaxClever can integrate into their existing system

### Key Features
- Automated classification of transactions using existing categories
- Self-learning engine that adapts to new categories
- Integration capability for TaxClever's existing system
- Production-ready, scalable architecture following AWS best practices

---

## Architecture Overview

### High-Level Architecture Components

#### Entry Point & Authentication
- **Lambda Orchestrator:** Single entry point Lambda accepting HTTP events
  - Accepts JWT tokens (pre-authenticated by TaxClever's system)
  - Extracts user ID and username from JWT payload (no signature verification needed)
  - Language: Python (preferred) with AWS Power Tools
  - TypeScript for AWS CDK infrastructure

#### AWS Bedrock & AI
- **Model:** Claude Haiku 4.5 (primary choice for cost-effective, quick inference)
  - Alternative models considered: Claude Sonnet, Amazon Nova, Cohere (not needed for this use case)
  - No embeddings required (no vector search needed)
- **AgentCore:** AI agent infrastructure for tool orchestration
- **Guardrails:** SOC 2 compliance, prompt versioning
- **Monitoring:** CloudWatch, CloudTrail, X-Ray for tracing agent decisions

#### Data Storage
- **DynamoDB:** 
  - Logging prompts and user interactions
  - Conversation session history
  - User isolation and document processing
- **S3:** Object storage for input/output data
- **RDS:** Storage of transaction and categorization data (mentioned in initial plan)

#### Internal Tools (To Be Defined)
- Tool to fetch client categories
- Tool to fetch user corrections
- Tool to log new categories to database
- HTTP-based APIs that agent can call

#### Logging & Monitoring
- **CloudWatch:** Standard logging (no fancy setup needed)
- **CloudTrail:** Audit trail
- **X-Ray:** Distributed tracing

---

## Integration Flow

### Transaction Processing Workflow
1. **User Upload:** User uploads transactions (e.g., Excel sheet) via TaxClever's web UI
2. **Storage:** Transactions stored in TaxClever's database
3. **Event Trigger:** DynamoDB stream or similar event fires when new transaction added
4. **API Call:** TaxClever's Lambda calls the orchestrator Lambda with:
   - Transaction details
   - Client ID
   - Pre-authenticated JWT token
5. **Categorization:** Orchestrator Lambda:
   - Extracts user info from JWT
   - Calls Bedrock Agent
   - Agent uses tools to fetch client categories and corrections
   - Returns categorization result
6. **Result Storage:** TaxClever stores result in their database
7. **User Feedback:** User sees categorized transactions on refresh; can make corrections

### Request Pattern
- **Synchronous:** Single transaction categorization requests
- **Async Behavior:** User doesn't wait for categorization (happens in background)
- **Batching:** TaxClever will handle batching on their side (e.g., 1000 transactions won't trigger 1000 API calls)
- **Performance Metrics:** RevStar to provide throughput metrics (transactions per minute/second)

---

## Scope Requirements

### In Scope (RevStar Responsibilities)

#### Infrastructure & Setup
- ✅ AWS service provisioning and configuration
- ✅ Lambda orchestrator implementation
- ✅ Bedrock AgentCore setup and configuration
- ✅ DynamoDB tables for logging and session history
- ✅ S3 bucket setup for data storage
- ✅ CloudWatch, CloudTrail, X-Ray monitoring setup
- ✅ CDK infrastructure code (TypeScript)
- ✅ SOC 2 compliance considerations in architecture
- ✅ Guardrails and prompt versioning

#### AI/ML Components
- ✅ Bedrock model configuration (Claude Haiku)
- ✅ AgentCore agent setup
- ✅ System prompts and prompt engineering
- ✅ Tool framework for calling external APIs
- ✅ Evaluation reports generation

#### Integration Layer
- ✅ Lambda function accepting HTTP events
- ✅ JWT token parsing (extract user ID, username from payload)
- ✅ API contract definition
- ✅ Error handling and logging

#### Documentation & Training
- ✅ POC documentation
- ✅ Service documentation
- ✅ Training materials
- ✅ Handoff documentation

#### Collaboration
- ✅ Weekly sync calls
- ✅ Slack channel for daily communication
- ✅ Daily/regular standups with delivery team
- ✅ Technical deep dive in Week 0

### Out of Scope (TaxClever Responsibilities)

#### Authentication & Authorization
- ❌ User authentication system (TaxClever already has this)
- ❌ API Gateway setup (TaxClever will integrate directly with Lambda)
- ❌ Cognito setup (not needed - using TaxClever's existing auth)

#### External APIs & Tools
- ❌ Implementation of APIs that agent will call (TaxClever will provide these)
- ❌ Data storage for transactions (TaxClever's existing system)
- ❌ Data storage for categories (TaxClever's existing system)
- ❌ Data storage for corrections (TaxClever's existing system)

#### Business Logic
- ❌ Transaction upload UI
- ❌ User-facing UI for viewing categorizations
- ❌ Event triggering logic (DynamoDB streams, etc.)
- ❌ Batching logic for API calls
- ❌ Final integration into TaxClever's production system

#### Data Provisioning
- ❌ Providing transaction data (TaxClever will call API with this)
- ❌ Providing category schemas (agent will fetch via tools)
- ❌ Providing correction data (agent will fetch via tools)

### Shared Responsibilities

#### API Contracts
- **RevStar:** Define required API contracts for tools (categories, corrections)
- **TaxClever:** Implement APIs matching the contracts
- **Timeline:** TaxClever to provide APIs as soon as requirements are known (even before Week 0)

#### Testing & Validation
- **RevStar:** Provide test cases and evaluation framework
- **TaxClever:** Provide test data and validation criteria

#### Performance & Scaling
- **RevStar:** Provide throughput metrics and throttling limits
- **TaxClever:** Implement rate limiting and batching based on metrics

---

## Technical Requirements

### Required APIs from TaxClever

The following APIs need to be provided by TaxClever (format TBD in implementation plan):

1. **Fetch Client Categories API**
   - Purpose: Agent needs to retrieve available categories for a specific client
   - Input: Client ID
   - Output: List of categories (schema to be defined)

2. **Fetch Corrections API**
   - Purpose: Agent needs to learn from past categorization mistakes
   - Input: Client ID (and potentially date range, transaction IDs)
   - Output: List of corrections where user corrected AI categorizations (schema to be defined)

3. **Additional Tools (TBD)**
   - More tools may be identified during technical deep dive
   - All tools will be HTTP-based APIs

### API Integration Contract

- **Entry Point:** Single Lambda function
- **Event Format:** HTTP request event
- **Authentication:** JWT token in request (pre-verified by TaxClever)
- **JWT Handling:** Extract payload only (username, user ID, etc.) - no signature verification needed
- **Response:** Categorization result (format TBD)

### Technology Stack

- **Infrastructure:** AWS CDK (TypeScript)
- **Lambda:** Python (preferred) with AWS Power Tools
- **AI Model:** Claude Haiku 4.5 (via Bedrock)
- **Agent Framework:** AWS Bedrock AgentCore
- **Storage:** DynamoDB, S3
- **Monitoring:** CloudWatch, CloudTrail, X-Ray

### Compliance Requirements

- **SOC 2:** Architecture must support SOC 2 compliance
- **Data Isolation:** Models deployed to TaxClever's AWS account (isolated)
- **Audit Trail:** CloudTrail for all API calls and agent decisions

---

## Delivery Process

### Timeline (5 Weeks)

**Week 0 (Kickoff)**
- Team introductions
- Role assignments
- Meeting cadence setup
- AWS account access provisioning
- Technical deep dive meeting
- Requirements finalization

**Week 1**
- Environment provisioning
- Service setup
- Initial infrastructure deployment

**Weeks 2-3**
- Core development
- Model configuration
- Tool integration
- API implementation
- Testing

**Week 4**
- Demo and feedback
- Adjustments and refinements
- Performance tuning

**Week 5**
- Documentation
- Training
- Handoff
- Final review

### Communication Plan

- **Weekly Sync Calls:** Scheduled regular meetings
- **Slack Channel:** Daily communication and updates
- **Standups:** Daily or every couple of days with delivery team
- **Documentation:** Continuous documentation throughout project

---

## Key Decisions & Agreements

### Architecture Decisions
1. **No API Gateway:** TaxClever will integrate directly with Lambda (simplifies integration)
2. **No Cognito:** Using TaxClever's existing authentication (JWT tokens)
3. **Single Entry Lambda:** One orchestrator Lambda as entry point
4. **Claude Haiku:** Cost-effective model choice (can upgrade to Opus if needed)
5. **No Embeddings:** Not needed for this use case (categories fit in context window)
6. **Synchronous API:** Single transaction categorization (TaxClever handles async/batching)

### Process Decisions
1. **Implementation Plan:** Greg to draft and share (target: next day after meeting)
2. **Technical Deep Dive:** Week 0, before development starts
3. **Early API Requirements:** RevStar to provide API requirements ASAP so TaxClever can prepare
4. **Collaborative Approach:** Daily/regular standups, not siloed work
5. **Foundation Focus:** Build solid bedrock foundation for future expansion

### Access & Environment
- **AWS Account:** TaxClever to create sub-account in their AWS organization
- **SSO Access:** RevStar team to get SSO access
- **GitHub:** TaxClever to provide GitHub repo access
- **Slack:** Shared Slack channel for communication

---

## Next Steps

### Immediate Actions

**RevStar (Greg Black):**
- [ ] Draft implementation plan (target: next day)
- [ ] Define API contracts for required tools
- [ ] Research Bedrock throttling and performance limits
- [ ] Share requirements list with TaxClever

**TaxClever (Jamil Shamy):**
- [ ] Review SOW and MSA
- [ ] Coordinate NDA/confidentiality agreement with lawyers
- [ ] Prepare AWS sub-account for RevStar access
- [ ] Set up GitHub repo and Slack channel
- [ ] Wait for API requirements, then implement APIs

**RevStar (David Mumford):**
- [ ] Send presentation and SOW
- [ ] Submit funding application (already in progress)
- [ ] Schedule kickoff call for early January
- [ ] Assign delivery team member

### Pre-Kickoff Preparation
- RevStar to provide API requirements as soon as possible
- TaxClever to implement APIs before Week 0 if possible
- Both teams to review implementation plan and provide feedback

---

## Open Questions & Follow-ups

1. **Tool Specifications:** Detailed API contracts for categories and corrections APIs (to be defined in implementation plan)
2. **Performance Metrics:** Specific throughput requirements and throttling limits (to be researched by RevStar)
3. **Error Handling:** Error response formats and retry logic (to be defined)
4. **Data Formats:** Transaction input format and categorization output format (to be defined)
5. **Testing Strategy:** Test data requirements and validation criteria (to be discussed in technical deep dive)

---

## Notes & Considerations

### TaxClever's Perspective
- Focus on building a solid foundation ("bedrock") to build upon
- Expectation of potential follow-up engagements (AWS has unlimited engagement opportunities)
- Prefers collaborative, involved approach rather than siloed work
- Very flexible on technical details, but wants clear requirements

### Compliance Notes
- SOC 2 compliance is important (Canadian requirements)
- All services deployed to TaxClever's AWS account (data isolation)
- Audit trail required for compliance

### Future Expansion
- This POC is foundation for future enhancements
- AWS funding available for subsequent phases
- Architecture should be extensible for additional features

---

## Meeting Participants

- **Jamil Shamy** - TaxClever (Technical Lead)
- **Fayez Nazzal** - TaxClever
- **David Mumford** - RevStar Consulting (Project Manager)
- **Greg Black** - RevStar Consulting (Technical Lead/Architect)

---

*Document created from meeting transcript dated December 11*

