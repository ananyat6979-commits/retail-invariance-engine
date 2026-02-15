# Retail Invariance Engine (RIE)
## Technical Design Document

---

## 1. System Overview

RIE is composed of:

1. Data Ingestion Layer
2. Provenance Chain
3. Invariance Engine
4. Gate Enforcement Layer
5. Audit Receipt Generator
6. Bedrock Narration Layer
7. Dashboard Interface

---

## 2. Architecture Diagram

POS/ERP → Ingestion → Hash Chain → JSD Engine → Policy Threshold → API Lock
                                                 ↓
                                              Audit Log
                                                 ↓
                                             Bedrock Narration
                                                 ↓
                                              Dashboard

---

## 3. Data Flow

Step 1:
POS + ERP transactions ingested.

Step 2:
Each transaction hash-chained (SHA256 + prev_hash).

Step 3:
For each SKU, sliding window histogram computed.

Step 4:
JSD computed between:
- Sales velocity distribution
- ERP price update distribution

Step 5:
If JSD > 0.45:
- SKU locked
- API update rejected
- Audit receipt generated

---

## 4. Core Algorithms

### Jensen-Shannon Divergence

Given distributions P and Q:

M = 0.5 * (P + Q)

JSD(P||Q) = 0.5 * KL(P||M) + 0.5 * KL(Q||M)

Where:

KL(P||M) = Σ P(i) log (P(i)/M(i))

Threshold:
- Warning: 0.35
- Lock: 0.45

---

## 5. Audit Receipt Structure

{
  sku,
  drift_score,
  timestamp,
  action,
  threshold,
  prev_hash,
  current_hash,
  narration
}

---

## 6. AWS Services Used

- Amazon Bedrock (LLM narration)
- AWS Lambda (drift engine)
- API Gateway (enforcement)
- S3 (immutable logs)
- Cognito (role-based unlock)
- CloudWatch (monitoring)
- Workshop Studio (real-time build)

---

## 7. Security Model

- No automatic override
- Admin-only manual unlock
- Full hash validation
- Immutable logs
- IAM-restricted endpoints

---

## 8. Scalability

- Microservices-based
- SKU-parallel computation
- Horizontal scaling via Lambda
- Supports thousands of SKUs

---

## 9. Deployment

- Docker container
- CloudFormation template
- CI/CD via GitHub Actions
