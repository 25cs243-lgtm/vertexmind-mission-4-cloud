# VertexMind Mission 4: Cloud Project & Portfolio

## Request Flow
Client -> CloudFront (HTTPS + OAC) -> S3 Private Static Bucket (Frontend)
                                  \-> Lambda Function URL / API -> DynamoDB (Items)

## Services Used
- **CloudFront:** Global HTTPS CDN, caching static assets, and Origin Access Control (OAC) to keep S3 private.
- **S3:** Private object storage for frontend files and attachments (no public bucket policy).
- **Lambda:** Serverless compute with least-privilege IAM role and locked CORS.
- **DynamoDB:** Managed NoSQL storage for application items with pay-per-request billing.

## Cost & Teardown
- **Scenario:** Low-traffic portfolio/demo workload within free-tier allowances.
- **Optimizations:** CloudFront caching, S3 lifecycle rules, no NAT Gateway.
- **Teardown:** Delete CloudFront distribution, empty/remove test buckets, remove Lambda/DynamoDB resources after review.
