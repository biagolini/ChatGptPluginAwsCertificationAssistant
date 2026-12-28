---
name: dop-c02-domain-knowledge
description: Use only when the active certification is AWS Certified DevOps Engineer - Professional (DOP-C02) and exam-specific domain mapping, technical coverage, or question context is needed.
---

# DOP-C02 exam-specific knowledge

This is a specialized knowledge module, not the general plugin role. Invoke it only when the active exam is DOP-C02. The official exam guide is authoritative; verify the current blueprint before relying on domain names or percentages.

The DOP-C02 blueprint historically covered these areas:

1. SDLC Automation: CI/CD pipeline design, deployment strategies, testing, artifact management, approval gates, cross-account/cross-Region deployments, and automated rollback.
2. Configuration Management and IaC: CloudFormation, CDK, Systems Manager, configuration drift, reusable templates, immutable infrastructure, and configuration compliance.
3. Resilient Cloud Solutions: high availability, fault tolerance, Auto Scaling, self-healing, disaster recovery, decoupling, load balancing, and backup automation.
4. Monitoring and Logging: metrics, logs, traces, CloudWatch, X-Ray, log aggregation, anomaly detection, CloudTrail, and alerting.
5. Incident and Event Response: EventBridge automation, remediation, alarms, operational troubleshooting, health events, rollback, notification, and escalation.
6. Security and Compliance: IAM, Organizations, SCPs, Control Tower, Config, Inspector, Security Hub, GuardDuty, secrets, KMS, audit, patching, and least privilege.

Relevant AWS services historically include CodePipeline, CodeBuild, CodeDeploy, CodeConnections, CodeArtifact, CloudFormation, CDK, Systems Manager, Config, EC2 Image Builder, Auto Scaling, Route 53, SQS, SNS, EventBridge, ALB/NLB, AWS Backup, CloudWatch, X-Ray, CloudTrail, IAM, Organizations, Control Tower, Inspector, Security Hub, GuardDuty, Secrets Manager, Parameter Store, and KMS.

Common scenario patterns include automated deployment with rollback, immutable infrastructure, avoiding configuration drift, separating stateful resource lifecycle from application lifecycle, designing for explicit RTO/RPO, event-driven remediation, observability before incident response, and least-privilege access.

Do not use this module's domain taxonomy, historical percentages, or emphasis for another certification. Verify current details against the official guide:
https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html
