# Smart Leave & Absence Management Engine

A full-cycle leave management system built on AWS.

## Architecture

- **Frontend**: S3 static website + Cognito authentication
- **API**: API Gateway REST API
- **Compute**: AWS Lambda (Python 3.12)
- **Database**: DynamoDB (3 tables)
- **Workflow**: AWS Step Functions
- **Notifications**: SNS + SES
- **Scheduler**: EventBridge

## AWS Services Used

| Service | Purpose |
|---|---|
| DynamoDB | Store leave requests, balances, config |
| Lambda | Business logic (submit, approve, refresh) |
| API Gateway | REST API endpoints |
| Step Functions | Multi-level approval workflow |
| SNS | Manager notifications |
| SES | Employee email notifications |
| S3 | Frontend hosting |
| Cognito | User authentication |
| EventBridge | Weekly balance refresh scheduler |

## Features

- Employee leave application with balance display
- Manager approval workflow via email link
- HR Admin approval for leaves > 5 days
- Automatic quota enforcement
- Overlap detection
- Weekly balance refresh with email summary
- Team absence calendar
- Downloadable leave report

## Live Demo

Employee Portal: http://leave-management-frontend-034255117456.s3-website.eu-north-1.amazonaws.com/login.html

## DynamoDB Schema

See `docs/dynamodb-schema.json`

## Step Functions Definition

See `docs/step-functions-definition.json`

## Configuration Management

HR can change leave rules without any code changes by updating
the Leave_Config table in DynamoDB:

| Field | Description | Example |
|---|---|---|
| leave_type | Type of leave | sick, casual, earned, unpaid |
| annual_quota | Days per year | 12 |
| carry_forward | Allow carry forward | true/false |
| max_carry_forward_days | Max days to carry | 5 |

Changes take effect on the next weekly refresh (every Monday 9am).
No code deployment required.
