# AWS Lambda Delivery Eligibility API

Serverless API that checks whether an order qualifies for free delivery, built with Amazon API Gateway, AWS Lambda, and Python.

**Skills demonstrated:** AWS Lambda · Amazon API Gateway (HTTP API) · Python · REST APIs · Input validation · Testing with curl

## How it works

1. A client sends an order to `POST /check-delivery`.
2. API Gateway passes the request to Lambda.
3. Lambda validates the order amount (missing, nonnumeric, and negative values get clear validation messages).
4. Orders of **NGN 10,000 or more** qualify for free delivery.
5. API Gateway returns the JSON result.

## Example

Request:

```json
{ "order_amount": 12000 }
```

Response:

```json
{ "order_amount": 12000, "currency": "NGN", "free_delivery": true }
```

## Verified tests

| Input | HTTP status | Result |
|---|---|---|
| NGN 12,000 | 200 | `free_delivery: true` |
| NGN 8,000 | 200 | `free_delivery: false` |
| Exactly NGN 10,000 | 200 | Qualifies |
| Missing amount | 400 | Validation message |
| Negative amount | 400 | Validation message |

## AWS configuration

- Region: `us-east-1`
- API: `delivery-eligibility-api` (HTTP API, `$default` stage, auto-deploy)
- Route: `POST /check-delivery`
- Lambda: `delivery-eligibility-check`, Python 3.14, handler `lambda_function.lambda_handler`

---

*Built by [Michael Onyekachukwu](https://github.com/Blazingteck) — Cloud Engineer (AWS) & Technical Support Specialist.*
