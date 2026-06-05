# Tender/RFP Compliance Copilot on AWS

A production-ready AWS prompt that helps proposal teams turn complex RFP, tender, RFQ, and security questionnaire documents into evidence-grounded compliance matrices, risk reports, and draft response workflows.

This repository was prepared for the AWS Prompt the Planet Challenge.

## What This Prompt Does

The prompt guides an agentic coding assistant through building an AWS-native document intelligence workflow for proposal and bid teams. It focuses on:

- Extracting mandatory requirements, deadlines, eligibility rules, scoring criteria, disqualification clauses, and response obligations.
- Creating a compliance matrix with source citations.
- Retrieving approved company evidence before drafting answers.
- Routing legal, pricing, certification, delivery date, missing-evidence, and low-confidence items to human review.
- Adding security, cost controls, monitoring, audit logs, retention, and deletion workflows before production deployment.

It is not a generic chat-with-PDF prompt. The goal is a traceable proposal workflow where every compliance claim is grounded in evidence.

## Target Users

- Startup founders responding to enterprise RFPs.
- Small GovCon and public sector bid teams.
- SaaS companies handling vendor assessments and security questionnaires.
- Technical proposal managers who need fast compliance matrices with citations.

## Copy-Paste Prompt

Use [`prompt.md`](./prompt.md) as the full system prompt.

The prompt starts by asking for the AWS region, deployment type, budget cap, document types, expected volume, evidence sources, output format, and human review threshold. It then produces architecture, deployment, security, cost, data flow, extraction, compliance matrix, review, IaC, and validation guidance.

## AWS Services Used

- Amazon S3
- AWS KMS
- Amazon EventBridge
- AWS Step Functions
- AWS Lambda
- Amazon DynamoDB
- Amazon Bedrock Data Automation
- Amazon Textract
- Amazon Bedrock Knowledge Bases
- Amazon OpenSearch Serverless
- Amazon Bedrock foundation models
- Amazon SQS
- Amazon SNS or Amazon SES
- Amazon CloudWatch
- AWS CloudTrail
- AWS Budgets
- AWS Cost Anomaly Detection
- AWS Config
- Amazon GuardDuty
- AWS Security Hub

## Expected Outputs

After a proof-of-concept run, the workflow should produce:

- `requirements.json`
- `compliance_matrix.csv`
- `risk_summary.md`
- `draft_responses.md`
- human review tasks for missing evidence, mandatory clauses, pricing commitments, certifications, legal commitments, deadlines, and disqualification risks

See [`examples/expected-outputs/`](./examples/expected-outputs/) for sample outputs.

## Architecture

See [`docs/architecture.md`](./docs/architecture.md) for the workflow and AWS service mapping.

```mermaid
flowchart LR
  A["RFP and evidence documents"] --> B["S3 intake bucket"]
  B --> C["EventBridge"]
  C --> D["Step Functions workflow"]
  D --> E["Bedrock Data Automation or Textract"]
  E --> F["Requirement normalization"]
  F --> G["DynamoDB requirement records"]
  B --> H["Bedrock Knowledge Bases"]
  H --> I["OpenSearch Serverless vector index"]
  G --> J["Bedrock model reasoning"]
  I --> J
  J --> K["Compliance matrix and draft responses"]
  J --> L["SQS human review queue"]
  K --> M["S3 processed outputs"]
  D --> N["CloudWatch, CloudTrail, Budgets"]
```

## Repository Structure

```text
.
|-- README.md
|-- prompt.md
|-- assets/
|   `-- logo.png
|-- docs/
|   |-- architecture.md
|   `-- judging-criteria.md
|-- examples/
|   |-- sample-input.md
|   `-- expected-outputs/
|       |-- compliance_matrix.csv
|       |-- draft_responses.md
|       |-- requirements.json
|       `-- risk_summary.md
`-- schema/
    `-- requirement.schema.json
```

## How To Use

1. Copy the full prompt from [`prompt.md`](./prompt.md).
2. Paste it into an agentic coding assistant such as Kiro CLI, Claude Code, or another AWS-aware AI assistant.
3. Answer the setup questions:
   - AWS region
   - proof of concept or production
   - monthly budget cap
   - document types
   - monthly page volume
   - evidence sources
   - languages
   - output format
   - human review threshold
4. Ask the assistant to generate AWS CDK TypeScript or Terraform infrastructure.
5. Validate against a sample RFP and evidence bundle before deploying production resources.
6. Require human approval before processing sensitive documents or creating recurring-cost resources.

## Safety Rules

- Never claim compliance without evidence.
- Every requirement must include a source document and source page or section.
- Missing evidence for a mandatory requirement is a blocker.
- Legal, pricing, certification, SLA, delivery date, and bid/no-bid decisions require accountable human owners.
- Sensitive or customer-confidential documents should be processed only after data classification, retention, access control, and deletion workflows are defined.
- Do not store secrets in code. Use AWS Secrets Manager or AWS Systems Manager Parameter Store.

## Validation Checklist

The prompt requires validation for:

- schema correctness
- citation accuracy
- hallucination resistance when evidence is absent
- mandatory clause detection
- deadline extraction
- low-confidence routing
- cost alarm behavior
- access controls
- deletion workflow
- human review routing

## Known Limits

- AI-generated compliance analysis must be reviewed by humans.
- OCR and document extraction quality varies by language, scan quality, layout, and file format.
- AWS service availability, model access, and pricing vary by region.
- The system is a proposal workflow accelerator, not an official procurement portal, e-signature system, or final bid submission platform.

## License

MIT License. See [`LICENSE`](./LICENSE).
