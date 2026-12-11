# BenefitGuard

**A serverless fraud-screening system for state benefits applications, built on AWS with no custom code.**

BenefitGuard checks each benefits application (for example, unemployment insurance) against five fraud rules, gives it a risk score from 0 to 100 with plain-language reasons, and sends high-risk cases to a caseworker review queue with an email alert.

> All data in this project is synthetic. No real personal information was used.

---

## The problem

State benefits programs are a frequent target for organized fraud, often using stolen or made-up identities. Agencies need to stop fraud early **without** blocking the honest applicants who urgently need help, and every decision needs to be explainable to caseworkers, auditors and applicants.

## What it does

1. An application arrives through an API.
2. A workflow checks it against five fraud rules. Each rule that matches adds points and a plain-language reason.
3. The application gets a risk score (0–100) and one of three statuses:

| Score | Status | Meaning |
|---|---|---|
| 0–39 | `APPROVED` | Low risk, moves forward |
| 40–69 | `STEP_UP` | Medium risk, ask for extra identity verification instead of rejecting |
| 70–100 | `REVIEW` | High risk, sent to a caseworker and triggers an email alert |

4. The result is saved, and caseworkers can list every application waiting for review.

> `APPROVED` and `STEP_UP` are statuses returned to the caller. In a real deployment, the agency's application portal would act on them (for example, by prompting the applicant to verify their identity).

## Fraud rules

| Rule | What it checks | Points |
|---|---|---|
| `NO_STATE_RECORD` | The ID is not in state records | +30 |
| `IDENTITY_MISMATCH` | Name or date of birth does not match state records | +40 |
| `DISPOSABLE_EMAIL` | Email is from a throwaway email service | +15 |
| `ADDRESS_VELOCITY` | 3 or more other applications used this address in the last 30 days | +25 |
| `DEVICE_VELOCITY` | 5 or more applications came from this device in the last hour | +20 |
| `DUPLICATE_ID` | This ID already has an application on file | +35 |

`NO_STATE_RECORD` and `IDENTITY_MISMATCH` are two outcomes of the same identity check, so an application can only get one of them. The score is capped at 100.

## Architecture

```mermaid
flowchart LR
    A[Applicant or agency portal] -->|POST /applications| B[API Gateway<br/>HTTP API, throttled]
    C[Caseworker] -->|GET /cases| B
    B -->|StartSyncExecution| D[Step Functions<br/>BenefitGuardScoring]
    B -->|StartSyncExecution| E[Step Functions<br/>BenefitGuardCases]
    D --> F[(DynamoDB<br/>StateRecords)]
    D --> G[(DynamoDB<br/>Applications + 4 indexes)]
    E --> G
    D -->|score >= 70| H[SNS email alert]
    D -.-> I[CloudWatch dashboard + alarm]
```

### Scoring workflow

```mermaid
flowchart TD
    A{Fields present?} -->|no| X[Fail: missing fields]
    A -->|yes| B[Set up variables]
    B --> C[Look up state record]
    C --> D{Identity check}
    D --> E{Disposable email?}
    E --> F[Count same address]
    F --> G{Address ring?}
    G --> H[Count same device]
    H --> I{Device velocity?}
    I --> J[Check duplicate ID]
    J --> K{Duplicate ID?}
    K --> L[Decide status]
    L --> M[Save application]
    M --> N{High risk?}
    N -->|yes| O[Email caseworker]
    N -->|no| P[Return result]
    O --> P
```

Each decision box that matches adds points and a reason before moving to the next check.

## AWS services used

| Service | Role in the project |
|---|---|
| **API Gateway (HTTP API)** | Public endpoints, direct Step Functions integration, throttling (10 req/s, burst 20) |
| **Step Functions (Express, JSONata)** | Visual scoring workflow built in Workflow Studio |
| **DynamoDB** | State records and applications tables, with global secondary indexes for fast counts by address, device, ID and status |
| **SNS** | Email alerts for high-risk applications and workflow failures |
| **CloudWatch** | Dashboard (runs, failures, duration, API traffic and latency) and a failure alarm |
| **IAM** | Separate least-privilege roles for API Gateway and each workflow |
| **KMS** | Encryption at rest for both tables |

## Design decisions

- **Three outcomes, not two.** The `STEP_UP` tier reduces friction for honest applicants: slightly risky applications get extra verification instead of a rejection.
- **Explainable by default.** Every score comes with plain-language reasons, and every workflow run shows the exact path it took, which works as an audit trail.
- **Low-code.** A visual workflow is easier for a small agency IT team to read, audit and maintain than custom code.
- **Indexes designed around the questions.** Each global secondary index answers one fraud question, such as "how many applications used this address in the last 30 days?", so counts stay fast as data grows.
- **Serverless and pay-per-use.** No idle cost, and it scales automatically during claim surges.

## Security

- Synthetic data only
- Tables encrypted at rest with KMS
- Least-privilege IAM roles
- API throttling to limit abuse and cost

## Testing

Sample inputs are in [`test-inputs/`](test-inputs/).

| Test | File | Expected result |
|---|---|---|
| Clean applicant | `01-clean-applicant.json` | Score 0, `APPROVED` |
| Mismatch + disposable email | `02-mismatch-disposable-email.json` | Score 55, `STEP_UP` |
| Same input submitted again | `02-mismatch-disposable-email.json` | Score 90, `REVIEW`, email alert sent |
| Fraud ring (submit all 4 in order) | `03-fraud-ring.json` | 4th application gets `ADDRESS_VELOCITY`, score 55 |
| Missing fields | `04-missing-fields.json` | Workflow fails, CloudWatch alarm fires |

`state-records.json` contains the three synthetic state records loaded into the `BenefitGuard-StateRecords` table.

## Screenshots

| | |
|---|---|
| Fraud ring caught | ![Workflow graph](screenshots/workflow-fraud-ring.png) |
| Caseworker alert email | ![Alert email](screenshots/alert-email.png) |
| CloudWatch dashboard | ![Dashboard](screenshots/cloudwatch-dashboard.png) |
| Saved applications | ![DynamoDB items](screenshots/dynamodb-applications.png) |

## Limitations and next steps

This is a rules-based prototype. In production, I would:

- Combine rules with machine-learning risk models and real identity data sources, since fixed rules are easier for fraudsters to learn and work around
- Tune thresholds with real outcome data to balance false positives against missed fraud
- Make submissions idempotent so a retried request is not counted twice
- Add authentication and a caseworker interface to approve or deny cases, with a full audit log
- Address public-sector compliance requirements (for example StateRAMP), data retention and privacy policies

## Repository contents

```
README.md
workflows/      Exported Step Functions definitions
test-inputs/    Sample applications and state records
screenshots/    Console screenshots
```

---

Built by [Ornella T. S.](https://www.linkedin.com/in/ornellatchinda) · [Portfolio](https://ornellatchinda.netlify.app)
