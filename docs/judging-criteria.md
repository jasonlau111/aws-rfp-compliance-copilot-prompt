# Judging Criteria Map

This repository maps the prompt to the AWS Prompt the Planet Challenge quality standards.

## Clear and Actionable

- Starts with a concrete first question.
- Defines required inputs and safe defaults.
- Provides a phased path from preflight to proof of concept to production hardening.
- Includes a Step Functions workflow.
- Includes a JSON-compatible extraction schema.
- Defines exactly when to route items to human review.

## Production Ready

- Uses S3, KMS, IAM least privilege, CloudTrail, CloudWatch, DynamoDB, Step Functions, and Bedrock.
- Separates extraction, retrieval, reasoning, drafting, and review.
- Includes retry and failed-job handling through workflow design.
- Includes CI/CD, permission boundaries, private networking, backup, audit trail, and deletion workflow as hardening tasks.

## Security Controls

- No public S3 buckets.
- KMS encryption.
- IAM least privilege.
- CloudTrail and access logging.
- Secrets Manager or Systems Manager Parameter Store.
- Human approval before indexing sensitive documents.
- Optional GuardDuty, Security Hub, and Config for production accounts.

## Monitoring and Cost Controls

- AWS Budgets.
- AWS Cost Anomaly Detection.
- CloudWatch dashboards and alarms.
- S3 lifecycle rules.
- Page limits and proof-of-concept defaults.
- Model tiering for cheap classification and more expensive reasoning.

## Well Documented

- Explains target users and problem.
- Provides required inputs.
- Provides architecture, schema, workflow, review thresholds, cost controls, security controls, and known limits.
- Includes sample input and expected outputs.

## AWS Best Practices

- Serverless-first small team architecture.
- Managed document processing with Bedrock Data Automation and Textract.
- Bedrock Knowledge Bases for RAG.
- Least-privilege IAM.
- Encryption and logging by default.
- Human review for high-risk automated outputs.
- Cost-bounded proof of concept before production deployment.

## Competitive Differentiation

- Narrower and more business-critical than a generic document chatbot.
- Focuses on proposal compliance, which has direct revenue impact.
- Requires evidence-backed answers and citations.
- Detects disqualification risks and blockers.
- Supports public sector tenders, enterprise RFPs, and security questionnaires.
