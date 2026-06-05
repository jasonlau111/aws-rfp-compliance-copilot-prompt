# Architecture

Tender/RFP Compliance Copilot on AWS uses a serverless-first document intelligence workflow. The prompt is designed to start with a cost-bounded proof of concept and then guide production hardening.

## Default Data Flow

1. A proposal owner uploads an RFP, tender, RFQ, security questionnaire, or evidence document to Amazon S3.
2. Amazon EventBridge triggers a Step Functions workflow.
3. The workflow validates document metadata, object tags, and idempotency keys.
4. Amazon Bedrock Data Automation extracts structured content from documents. Amazon Textract is used as a fallback when BDA is unavailable or when forms, tables, or OCR-specific extraction is required.
5. Lambda functions normalize extracted requirements into a JSON-compatible schema.
6. DynamoDB stores opportunity metadata, processing state, requirement records, review tasks, and audit-friendly status updates.
7. Company evidence is indexed with Amazon Bedrock Knowledge Bases and OpenSearch Serverless.
8. A Bedrock foundation model analyzes risk and drafts responses only from retrieved evidence.
9. Mandatory, ambiguous, low-confidence, stale-evidence, legal, pricing, certification, SLA, delivery-date, and disqualification-risk items are routed to a human review queue.
10. Final artifacts are written to S3 and monitored with CloudWatch, CloudTrail, AWS Budgets, and Cost Anomaly Detection.

## Service Mapping

| Layer | AWS Services | Purpose |
| --- | --- | --- |
| Intake | Amazon S3, AWS KMS | Secure document storage and encryption |
| Events | Amazon EventBridge | Start processing when new files arrive |
| Workflow | AWS Step Functions | Traceable multi-stage orchestration |
| Compute | AWS Lambda | Validation, transformation, routing, output generation |
| Extraction | Bedrock Data Automation, Textract | Structured extraction from PDFs, scanned files, forms, and tables |
| Retrieval | Bedrock Knowledge Bases, OpenSearch Serverless | Evidence-grounded retrieval over company material |
| Reasoning | Bedrock foundation models | Risk analysis, response drafting, summarization |
| State | DynamoDB | Requirement records, status, review tasks, idempotency |
| Review | SQS, SNS or SES | Human review queue and notifications |
| Monitoring | CloudWatch, CloudTrail | Logs, metrics, dashboards, alarms, audit history |
| Cost | AWS Budgets, Cost Anomaly Detection | Monthly cap and anomaly alerts |
| Production hardening | AWS Config, GuardDuty, Security Hub | Governance and security posture |

## State Machine

```text
ValidateUpload
ClassifyDocument
ExtractStructuredFieldsWithBDAOrTextract
NormalizeRequirements
ScoreRiskAndMandatoryClauses
RetrieveEvidenceFromKnowledgeBase
GenerateComplianceMatrix
GenerateDraftResponses
CreateHumanReviewTasks
PersistOutputs
NotifyReviewers
```

Each state should include retry rules for throttling and service errors. Failed jobs should enter a dead-letter path with enough context for manual inspection.

## Proof-of-Concept Defaults

- One active opportunity.
- One S3 bucket.
- One KMS key.
- One Step Functions state machine.
- DynamoDB on-demand capacity.
- Small sample documents, ideally 20 pages or fewer.
- Monthly budget cap of 100 USD unless the user chooses another cap.
- No always-on review UI unless explicitly requested.
- Human approval before processing sensitive data or creating recurring-cost resources.

## Production Hardening

Production deployments should add:

- separate dev and production environments
- CI/CD with AWS CDK TypeScript or Terraform
- permission boundaries
- private networking where required
- document-level access controls
- reviewer audit trail
- object retention and deletion workflow
- backup and disaster recovery plan
- red-team tests for hallucination, citation, and evidence leakage
- AWS Config, GuardDuty, and Security Hub where appropriate

## Security Principles

- No public S3 buckets.
- KMS encryption for S3, DynamoDB, OpenSearch Serverless, and logs where supported.
- Least-privilege IAM for each workflow stage.
- CloudTrail for API audit logs.
- Secrets in AWS Secrets Manager or AWS Systems Manager Parameter Store.
- Human approval before indexing customer-confidential or government data.
- Data residency review when regulated or public sector documents are processed.

## Cost Controls

- AWS Budget for the monthly cap.
- Cost Anomaly Detection.
- S3 lifecycle rules for temporary extraction artifacts.
- Page limits for proof-of-concept processing.
- Separate cheap classification models from more expensive reasoning models when possible.
- Explicit warnings for variable-cost services such as Bedrock inference, Bedrock Data Automation, Textract, Knowledge Bases, and OpenSearch Serverless.
