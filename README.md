# TaxClever Transaction Categorization POC

**Automated transaction categorization system using AWS Bedrock AgentCore**

[![AWS](https://img.shields.io/badge/AWS-Bedrock-orange)](https://aws.amazon.com/bedrock/)
[![Claude](https://img.shields.io/badge/Claude-Haiku%204.5-blue)](https://www.anthropic.com/claude)
[![POC Funding](https://img.shields.io/badge/Funding-AWS%20POC%20Program-green)](https://aws.amazon.com/)

---

## Overview

This POC demonstrates an AI-powered transaction categorization system built on AWS Bedrock AgentCore. The system automatically classifies bank transactions, learns from user corrections, and adapts to new categories dynamically.

**Key Features:**
- ✨ Automated transaction categorization using Claude Haiku 4.5
- 🧠 Self-learning engine that improves with user corrections
- 🔄 Dynamic category management
- 🔌 REST API integration with existing TaxClever system
- 📊 Comprehensive monitoring and observability
- 🔒 SOC 2 compliant architecture

**Project Details:**
- **Timeline:** 5 weeks (Early January 2025)
- **Cost:** $23,000 (AWS POC Funding - $0 net investment)
- **Client:** TaxClever
- **Partner:** RevStar Consulting
- **Technical Lead:** Greg Black

---

## AgentCore QuickStart Template

**This implementation is based on the official AgentCore QuickStart template:**

🔗 **Template Repository:** [gblack686-revstar/Bedrock-AgentCore-QuickStart](https://github.com/gblack686-revstar/Bedrock-AgentCore-QuickStart)

The template provides:
- Proven architecture patterns for AgentCore applications
- Reference implementations for Lambda integration
- CDK infrastructure examples
- Best practices for agent development
- Deployment scripts and utilities

**Use this template as the starting point for implementing the plan outlined in this repository.**

---

## Quick Start

### Prerequisites

- AWS account with appropriate permissions
- AWS CLI configured
- Node.js 18+ and npm
- Python 3.12+
- AWS CDK CLI: `npm install -g aws-cdk`
- AgentCore CLI: `pip install bedrock-agentcore-starter-toolkit`

### Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/gblack686-revstar/quickstart-tax-clever-amacc.git
   cd quickstart-tax-clever-amacc
   ```

2. **(Optional) Clone the AgentCore QuickStart template for reference**
   ```bash
   git clone https://github.com/gblack686-revstar/Bedrock-AgentCore-QuickStart.git agentcore-quickstart
   ```

3. **Install dependencies**
   ```bash
   # CDK dependencies
   cd infra && npm install

   # Lambda dependencies
   cd ../functions/orchestrator && pip install -r requirements.txt

   # AgentCore dependencies
   cd ../../agentcore_agents && pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   export AWS_PROFILE=taxclever-dev
   export AWS_REGION=us-east-1
   export ENVIRONMENT=dev
   export TAXCLEVER_API_BASE_URL=https://dev-api.taxclever.com
   ```

5. **Deploy infrastructure**
   ```bash
   cd infra
   npx cdk bootstrap --profile taxclever-dev
   npx cdk deploy --profile taxclever-dev
   ```

6. **Deploy AgentCore agent**
   ```bash
   cd ../agentcore_agents
   agentcore configure --entrypoint app.py --name taxclever-categorization-agent --region us-east-1 --non-interactive
   agentcore launch
   ```

7. **Test the system**
   ```bash
   cd ../scripts
   ./test-api.sh
   ```

---

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│  TaxClever UI   │
│  (Transaction   │
│    Upload)      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│         TaxClever System (Existing)                  │
│  ┌──────────────┐      ┌──────────────┐            │
│  │   Database   │◄─────│   Lambda     │            │
│  │              │      │              │            │
│  └──────────────┘      └──────┬───────┘            │
└─────────────────────────────────┼────────────────────┘
                                  │ Event Trigger
                                  ▼
┌─────────────────────────────────────────────────────┐
│           RevStar POC System (AWS)                   │
│                                                      │
│  ┌──────────────────────────────────────────────┐  │
│  │      Lambda Orchestrator (Entry Point)       │  │
│  │  • Parse HTTP Event                          │  │
│  │  • Extract JWT (User ID, Username)           │  │
│  │  • Call AgentCore Runtime                    │  │
│  └───────────────┬──────────────────────────────┘  │
│                  │                                   │
│                  ▼                                   │
│  ┌──────────────────────────────────────────────┐  │
│  │    AWS Bedrock AgentCore Runtime             │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │  Claude Haiku 4.5                      │  │  │
│  │  │  • Categorization Logic                │  │  │
│  │  │  • Self-Learning Engine                │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │                                               │  │
│  │  Tools:                                       │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐     │  │
│  │  │  Fetch   │ │  Fetch   │ │   Log    │     │  │
│  │  │Categories│ │Corrections│ │Categories│     │  │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘     │  │
│  └───────┼────────────┼────────────┼───────────┘  │
│          │            │            │               │
│          ▼            ▼            ▼               │
│  ┌──────────────────────────────────────────────┐ │
│  │    TaxClever API Endpoints (To Provide)      │ │
│  │  • GET /api/categories/{clientId}            │ │
│  │  • GET /api/corrections/{clientId}           │ │
│  │  • POST /api/categories/{clientId}           │ │
│  └──────────────────────────────────────────────┘ │
│                                                    │
│  Storage & Monitoring:                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │ DynamoDB │ │    S3    │ │CloudWatch│          │
│  │(Sessions)│ │(Artifacts)│ │(Logs)    │          │
│  └──────────┘ └──────────┘ └──────────┘          │
└────────────────────────────────────────────────────┘
```

### Data Flow

1. User uploads transactions → TaxClever UI
2. Transactions stored → TaxClever Database
3. Event triggered → DynamoDB Stream
4. TaxClever Lambda calls → Orchestrator Lambda (with JWT token)
5. Orchestrator extracts user info from JWT
6. Orchestrator invokes → AgentCore Runtime
7. Agent executes:
   - Fetches client categories (Tool 1)
   - Fetches user corrections (Tool 2)
   - Analyzes transaction with Claude Haiku
   - Returns categorization result
8. Result logged → DynamoDB and S3
9. Response returned → TaxClever
10. User views categorized transactions
11. User corrections fed back for learning

---

## Project Structure

```
quickstart-tax-clever-amacc/
├── agentcore-quickstart/          # Submodule: AgentCore template
├── agentcore_agents/              # AI Agent implementation
│   ├── app.py                     # Main agent logic
│   ├── tools/                     # Custom tools
│   ├── prompts/                   # System prompts
│   ├── evaluations/               # Test datasets
│   └── config/                    # Agent configuration
├── functions/                     # Lambda functions
│   └── orchestrator/              # Entry point Lambda
├── infra/                         # CDK infrastructure
│   ├── lib/                       # Stack definitions
│   └── bin/                       # CDK app
├── scripts/                       # Deployment scripts
├── docs/                          # Documentation
│   ├── architecture/              # Architecture docs
│   ├── api/                       # API specifications
│   ├── development/               # Development guides
│   ├── deployment/                # Deployment guides
│   └── handoff/                   # Handoff materials
├── config/                        # Configuration files
│   ├── environment.yaml           # Environment settings
│   ├── api-contracts.yaml         # TaxClever API specs
│   └── monitoring.yaml            # CloudWatch configuration
├── tests/                         # Tests
├── IMPLEMENTATION_PLAN.md         # Detailed implementation plan
└── README.md                      # This file
```

---

## Configuration

### Environment Variables

Set the following environment variables before deployment:

```bash
# AWS Configuration
export AWS_PROFILE=taxclever-dev
export AWS_REGION=us-east-1
export AWS_ACCOUNT_ID=<your-account-id>

# Environment
export ENVIRONMENT=dev  # dev | staging | prod

# TaxClever API
export TAXCLEVER_API_BASE_URL=https://dev-api.taxclever.com

# AgentCore
export AGENTCORE_RUNTIME_NAME=taxclever-categorization-agent

# Storage
export DYNAMODB_SESSION_TABLE=taxclever-agent-sessions
export S3_ARTIFACTS_BUCKET=taxclever-agent-artifacts
```

### Configuration Files

- **`config/environment.yaml`**: Environment-specific settings (dev/staging/prod)
- **`config/api-contracts.yaml`**: TaxClever API contract specifications
- **`config/monitoring.yaml`**: CloudWatch alarms and metrics
- **`agentcore_agents/config/agent_config.yaml`**: Agent settings and model parameters

---

## API Integration

### Orchestrator Lambda API

**Endpoint:** Lambda function URL (provided after deployment)

**Request:**
```json
{
  "transaction": {
    "transactionId": "txn_12345",
    "description": "STARBUCKS STORE #12345",
    "amount": 5.75,
    "date": "2024-12-11",
    "currency": "USD"
  },
  "clientId": "client_12345",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:**
```json
{
  "transactionId": "txn_12345",
  "categorization": {
    "categoryId": "cat_002",
    "categoryName": "Food & Beverages",
    "confidence": 0.92,
    "reasoning": "Transaction from Starbucks matches Food & Beverages category"
  },
  "suggestions": [
    {
      "categoryId": "cat_003",
      "categoryName": "Entertainment",
      "confidence": 0.15
    }
  ],
  "metadata": {
    "processingTimeMs": 847,
    "modelUsed": "anthropic.claude-haiku-4.5-v1:0",
    "timestamp": "2024-12-11T10:30:00Z"
  },
  "status": "success"
}
```

### Required TaxClever APIs

TaxClever must implement the following APIs (see `config/api-contracts.yaml`):

1. **GET /api/categories/{clientId}** - Fetch available categories
2. **GET /api/corrections/{clientId}** - Fetch user corrections
3. **POST /api/categories/{clientId}** - Log new category suggestions

---

## Monitoring

### CloudWatch Dashboards

- **Operational Dashboard**: Request volume, errors, latency
- **Business Metrics Dashboard**: Categorization accuracy, correction rate, cost per transaction

### Key Metrics

- **CategorizationAccuracy**: Percentage of correct categorizations
- **ProcessingDuration**: Time to categorize a transaction
- **ToolCallLatency**: Time for external API calls
- **CostPerRequest**: Cost per categorization
- **CorrectionRate**: Percentage of user corrections

### Alarms

- High error rate (>10 errors/minute)
- High latency (>5 seconds)
- Throttled requests
- Low categorization accuracy (<80%)

### X-Ray Tracing

Distributed tracing enabled for:
- Lambda orchestrator
- AgentCore runtime
- Tool invocations

---

## Testing

### Run Tests

```bash
# Unit tests
cd tests/integration
pytest test_orchestrator.py
pytest test_agentcore.py

# E2E tests
cd ../e2e
pytest test_categorization_flow.py

# Load testing
cd ../../scripts
python performance-test.py
```

### Evaluation

```bash
cd agentcore_agents/evaluations
python evaluation_report.py
```

---

## Deployment

### Development Environment

```bash
export ENVIRONMENT=dev
cd infra
npx cdk deploy --profile taxclever-dev
```

### Staging Environment

```bash
export ENVIRONMENT=staging
cd infra
npx cdk deploy --profile taxclever-staging
```

### Production Environment

```bash
export ENVIRONMENT=prod
cd infra
npx cdk deploy --profile taxclever-prod
```

### Automated Deployment

```bash
cd scripts
./deploy-taxclever.sh <client-name> <aws-profile>
```

---

## Documentation

Comprehensive documentation is available in the `docs/` directory:

- **Architecture**: System design, data flows, integration points
- **API**: API specifications, error responses, examples
- **Development**: Agent customization, tool development, prompt engineering
- **Deployment**: Environment setup, deployment procedures, troubleshooting
- **Handoff**: Training materials, access checklist, next steps

Key documents:
- [Implementation Plan](IMPLEMENTATION_PLAN.md)
- [Architecture Review Summary](notes/architecture-review-summary.md)
- [API Contracts](config/api-contracts.yaml)

---

## Support & Contact

**RevStar Consulting:**
- Technical Lead: Greg Black
- Project Manager: David Mumford

**TaxClever:**
- Technical Lead: Jamil Shamy

**Communication:**
- Slack: #taxclever-poc
- Weekly sync calls
- Daily standups

---

## Timeline

- **Week 0**: Kickoff & Environment Setup
- **Week 1**: Infrastructure Foundation
- **Week 2**: Core Development - Agent Intelligence
- **Week 3**: Integration & Testing
- **Week 4**: Refinement & Demo
- **Week 5**: Documentation, Training & Handoff

See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) for detailed timeline.

---

## License

This project is proprietary to TaxClever and RevStar Consulting.
Developed under AWS POC Funding Program.

---

## Acknowledgments

- **AWS Bedrock Team** for AgentCore platform
- **Anthropic** for Claude AI models
- **RevStar Consulting** for technical expertise
- **TaxClever** for collaboration and partnership

---

**Ready to categorize transactions with AI?** 🚀

For questions or support, refer to the comprehensive documentation in the `docs/` directory or contact the project team.
