# Deployment Architecture

> **Owner:** AI Architect · **Reviewer:** Platform Tech Lead · **Status:** Draft · **Last updated:** YYYY-MM-DD

How the solution is deployed on AWS: accounts, environments, network and runtime placement.

## Accounts & Environments

- dev / test / prod accounts, landing-zone alignment.

## Network

- VPC, subnets, VPC endpoints / PrivateLink for Bedrock, egress controls.

## Compute & Runtime

- Where agents and APIs run; see [ADR-002](../03-decisions/ADR-002-runtime-selection.md).

## Data Stores

- Vector DB, session store, S3 buckets, encryption (KMS).

## CI/CD

- Pipeline overview; IaC lives in [08-reference-implementation/infra](../08-reference-implementation/infra/).

## Resilience

- Multi-AZ, backups, DR approach.
