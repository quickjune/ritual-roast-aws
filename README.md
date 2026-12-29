# ☕ Ritual Roast: One App, Three AWS Architectures

A recipe contest web app for Ritual Roast, a fictional UK coffee-shop chain, built three times to compare **EC2**, **containers** and **serverless** on AWS.

📖 **Full write-up:** [Ritual Roast: I Built the Same App on AWS Three Times](https://medium.com/@pawararjun0802/ritual-roast-i-built-the-same-app-on-aws-three-times-a6b8dedfd389)

> Source code upload is in progress.

## What the app does

- Visitors submit a snack, dessert or beverage recipe through a simple form.
- Submissions appear on a public recipe gallery.
- The head chef reviews the entries and picks a winner.

## The three versions

| | V1: Three-tier | V2: Containers | V3: Serverless |
|---|---|---|---|
| Frontend | React build served by Flask | Next.js | HTML, CSS, JavaScript on S3 |
| Backend | Flask on EC2 | Flask on ECS Fargate | Python on Lambda |
| Database | RDS MySQL | RDS MySQL | DynamoDB |
| Entry point | Application Load Balancer | ALB with path routing | CloudFront and API Gateway |
| Scaling | Auto Scaling group (2 to 4) | Per ECS service | Automatic |

### Version 1: Three-tier on EC2

```mermaid
flowchart LR
  U[Browser] --> A[Load Balancer]
  A --> E[EC2 Auto Scaling<br/>Flask :5000]
  E --> R[(RDS MySQL<br/>Multi-AZ)]
  E -.-> S[S3 source code]
  E -.-> M[Secrets Manager]
```

**Pros:** full control, survives instance failure, scales out, private app and data tiers.
**Cons:** servers to patch, slower boot, frontend and backend scale together, always-on cost.

### Version 2: Containers on ECS Fargate

```mermaid
flowchart LR
  U[Browser] --> A[Load Balancer]
  A -->|pages| N[Next.js :3000]
  A -->|/api| F[Flask :5000]
  F --> R[(RDS MySQL)]
  F -.-> M[Secrets Manager]
```

**Pros:** no application servers, independent scaling and deployment, consistent images.
**Cons:** more moving parts, VPC, NAT, ALB and RDS costs remain, manual releases.

### Version 3: Serverless

```mermaid
flowchart LR
  U[Browser] --> C[CloudFront] --> S[S3 static site]
  U --> G[API Gateway]
  G -->|POST| L1[Lambda AddRecipe]
  G -->|GET| L2[Lambda GetRecipe]
  L1 --> D[(DynamoDB)]
  L2 --> D
```

**Pros:** pay per use, automatic scaling, very little to operate.
**Cons:** cold starts, table scans grow costly, public API needs protection, tied to AWS.

## Network design (V1 and V2)

- VPC `10.16.0.0/16` in London (`eu-west-2`), split into public, application and data subnets across two Availability Zones.
- The load balancer accepts port 80, the application accepts traffic only from the load balancer, and the database accepts port 3306 only from the application and itself.

## Repository layout

```
v1-ec2/          Flask app, built frontend, EC2 user data script
v2-containers/   backend/ (Flask + Dockerfile), frontend/ (Next.js + Dockerfile)
v3-serverless/   Static site and Lambda functions
```

## Running it

Running these creates billable AWS resources. Delete them when you finish.

**Version 1**
1. Create the VPC, an RDS MySQL database and a Secrets Manager secret with `host`, `username`, `password`, `dbname` and `port`.
2. Set your secret ID in `ritual-roast.py` and your bucket name in `user-data.sh`.
3. Upload `v1-ec2/` to the bucket, then use the script as launch template user data.

**Version 2**
1. Set the region and secret ID in `backend/app.py`.
2. Build both images and push them to Amazon ECR.
3. Create two Fargate services (ports 3000 and 5000) and route `/api/*` to the backend. Its health check is `/api/health`.

**Version 3**
1. Create a DynamoDB table named `recipes` with a string partition key `id`.
2. Deploy the two Lambda functions behind API Gateway.
3. Set your API URL in `recipe_api.js` and upload the site to S3.

## Known limitations and next steps

- HTTP only on the load balancer; add HTTPS.
- IAM permissions are broad; move to least privilege.
- V1 `/get_recipe` returns submitter email addresses; remove them from the response.
- V2 reuses the database credentials read at startup; re-fetch them after rotation.
- V3 renders submitted text with `innerHTML`; escape it to prevent script injection.
- V3 `AddRecipe` does not yet store `description_nutrition`.
- Add infrastructure as code, CI/CD and recipe moderation.

## Author

**Arjun Pawar**, AWS Certified Solutions Architect (Associate)
