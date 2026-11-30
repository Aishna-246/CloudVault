# CloudVault

### Cloud-Based File Deduplication and Asynchronous Processing System Using AWS

**UCS531 — Cloud Computing Project**

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)
![Deployment](https://img.shields.io/badge/Deployment-Amazon_EC2-green)
![Database](https://img.shields.io/badge/Database-DynamoDB-4053D6)

## Overview

CloudVault is a multi-tenant cloud-based file storage and automated processing system built using Amazon Web Services (AWS).

It provides secure file uploads, tenant-scoped deduplication, asynchronous image and PDF processing, metadata management and reliable failure handling.

The application backend and background processing worker are deployed on Amazon EC2, while storage, database and messaging operations are handled by managed AWS services.

## Application Access

**Deployment platform:** Amazon EC2  
**AWS Region:** ap-southeast-2 (Sydney)  
**Deployment method:** AWS CloudFormation  
**Access method:** Secure SSH tunnel

The application is cloud-hosted and accessible through an authenticated SSH tunnel.

| Resource | URL |
|---|---|
| Dashboard | [Open CloudVault](http://localhost:5173) |
| Interactive API Documentation | [Swagger UI](http://localhost:5173/docs) |
| Health Check | [Application Health](http://localhost:5173/health) |
| OpenAPI Specification | [OpenAPI JSON](http://localhost:5173/openapi.json) |
| Source Code | [GitHub Repository](https://github.com/Aishna-246/CloudVault) |

Application URLs require an active SSH tunnel or a locally running backend. Public HTTPS access is not currently configured.

The health endpoint verifies application liveness, not connectivity to every AWS service.

## Problem Statement

Traditional file storage applications face challenges such as:

- Redundant storage of identical files.
- Increased response times due to synchronous processing.
- Unauthorized access to user-specific files.
- Limited mechanisms for handling processing failures.
- Manual and inconsistent infrastructure configuration.

CloudVault addresses these challenges by integrating cloud storage, hash-based deduplication, asynchronous message queuing and secure access control into a unified application.

## Objectives

- Implement secure cloud-based file storage.
- Reduce redundant storage through SHA-256 deduplication.
- Enable asynchronous file processing using Amazon SQS.
- Automatically process images and PDF documents.
- Maintain tenant isolation and secure resource access.
- Implement automatic retries and dead-letter queues.
- Automate AWS infrastructure provisioning.
- Demonstrate a working cloud application hosted on Amazon EC2.

## Key Features

### Secure File Storage

Original and processed files are stored in separate private Amazon S3 buckets.

File uploads and downloads use temporary presigned URLs, allowing authorized users to transfer files without exposing AWS credentials.

### SHA-256 Deduplication

Each file is identified using its SHA-256 content hash.

When the same tenant uploads identical content, CloudVault creates another logical file reference instead of storing another original copy.

Deduplication is tenant-scoped to prevent unauthorized cross-tenant content access.

### Multi-Tenant Architecture

The application supports multiple users sharing the same infrastructure while maintaining logically isolated file records.

Each tenant authenticates using an individual application token.

### Asynchronous File Processing

Amazon SQS decouples file uploads from processing operations.

A Python background worker retrieves queued jobs and processes files independently of the upload request.

### Automated Image Processing

- Image resizing.
- JPEG optimization.
- Watermark application.
- Thumbnail generation.
- Image validation.

### Automated PDF Processing

- PDF validation.
- Watermark application.
- Content stream compression.
- Processing limits and timeout handling.

### Reliable Failure Handling

Failed processing operations are retried automatically. Jobs that repeatedly fail are routed to a dead-letter queue for further investigation.

### Storage Analytics

The dashboard displays metadata-derived metrics including:

- Number of uploaded files.
- Logical storage usage.
- Physical storage usage.
- Deduplication savings.
- File processing status.

These metrics represent application-recorded storage usage, not exact AWS billing estimates.

## System Architecture

```mermaid
flowchart TD
    U[User / Web Browser]

    subgraph AWS[AWS Cloud - Sydney Region]
        subgraph EC2[Amazon EC2 - Ubuntu 24.04]
            API[FastAPI Backend]
            W[Python Background Worker]
        end

        R[(S3 Raw Bucket)]
        P[(S3 Processed Bucket)]

        D1[(DynamoDB Files Table)]
        D2[(DynamoDB UserFiles Table)]

        Q[Amazon SQS Job Queue]
        DLQ[Dead Letter Queue]

        IAM[AWS IAM Runtime Role]
        CF[AWS CloudFormation]

        API -->|Metadata and status| D1
        API -->|Tenant references| D2
        API -->|Verify original| R
        API -->|Enqueue job| Q
        P -.->|Signed download access| API

        Q -->|Processing message| W
        Q -->|Repeated failures| DLQ

        R -->|Original file| W
        W -->|Processed file| P
        W -->|Update status| D1

        IAM -.-> API
        IAM -.-> W

        CF -.-> EC2
        CF -.-> R
        CF -.-> P
        CF -.-> D1
        CF -.-> D2
        CF -.-> Q
        CF -.-> IAM
    end

    U <-->|SSH tunnel and REST API| API
    U -->|Presigned PUT| R
    P -->|Presigned GET| U
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Amazon EC2 | Application hosting |
| Amazon S3 | Object storage |
| Amazon DynamoDB | Metadata management |
| Amazon SQS | Asynchronous message queuing |
| AWS IAM | Resource authorization |
| AWS CloudFormation | Infrastructure as Code |
| Python 3.12 | Application and processing logic |
| FastAPI | REST API backend |
| Boto3 | AWS SDK for Python |
| HTML, CSS, JavaScript | Web dashboard |
| Pillow | Image processing |
| PyPDF | PDF processing |
| ReportLab | PDF watermark generation |
| SHA-256 | Content hashing |
| Systemd | Persistent application services |
| Pytest and Moto | Automated testing |

## Application Workflow

1. The user authenticates using a tenant-specific token.
2. The browser calculates the SHA-256 hash of the selected file.
3. The backend checks whether identical content already exists for the tenant.
4. If a duplicate exists, a new logical reference is created.
5. Otherwise, the backend generates a presigned S3 upload URL.
6. The browser uploads the original file directly to Amazon S3.
7. The backend verifies the uploaded object's checksum, size and content type.
8. A processing job is submitted to Amazon SQS.
9. The background worker receives the job.
10. The worker validates and processes the original file.
11. Processed content is uploaded to the processed S3 bucket.
12. DynamoDB is updated with the processing result.
13. The processed file becomes available for secure download.

### File Processing Lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED: Upload confirmed
    QUEUED --> PROCESSING: Worker claims job
    PROCESSING --> READY: Processing successful
    PROCESSING --> QUEUED: Retryable failure
    PROCESSING --> FAILED: Attempts exhausted
    READY --> [*]
    FAILED --> [*]
```

## AWS Infrastructure

| AWS Resource | Configuration |
|---|---|
| EC2 Instance | t3.micro |
| Operating System | Ubuntu 24.04 LTS |
| EBS Storage | 15 GiB encrypted gp3 |
| Raw S3 Bucket | Private, encrypted object storage |
| Processed S3 Bucket | Private, encrypted object storage |
| DynamoDB | Two metadata tables |
| SQS | Standard processing queue |
| Dead-Letter Queue | Failed message handling |
| IAM | Scoped EC2 runtime role |
| Security Group | Restricted SSH access |
| CloudFormation | Automated resource provisioning |

### CloudFormation Stacks

- `cloudvault-foundation` — Storage, database, messaging and IAM infrastructure.
- `cloudvault-compute` — EC2 application hosting infrastructure.

Infrastructure templates:

- [Core Infrastructure](infra/core.yaml)
- [EC2 Compute Infrastructure](infra/compute.yaml)
- [Optional Budget Configuration](infra/budget.yaml)
- [Infrastructure Documentation](infra/README.md)

## Database Design

### Files Table

Stores the master record associated with a tenant's unique file content.

| Attribute | Description |
|---|---|
| file_hash | Partition key containing tenant ID and SHA-256 hash |
| raw_key | Original S3 object key |
| size_bytes | Original file size |
| content_type | Uploaded file type |
| status | Current processing status |
| processed_key | Processed object location when available |

The partition key uses the following structure:

```text
<tenant_id>:<sha256_hash>
```

### UserFiles Table

Stores individual logical file references.

| Attribute | Description |
|---|---|
| user_id | Partition key |
| file_id | Sort key |
| filename | User-facing filename |
| file_hash | Reference to master file |
| created_at | Creation timestamp |

This design allows multiple logical references to share the same underlying file within a tenant.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Application liveness |
| POST | /api/files/check-hash | Check and link duplicate content |
| POST | /api/files/initiate-upload | Initiate upload and generate signed URL |
| POST | /api/files/confirm-upload | Verify upload and enqueue processing |
| GET | /api/files | List authenticated tenant files |
| GET | /api/files/{file_id}/download | Generate a signed download URL |
| GET | /api/stats | Retrieve tenant storage metrics |

Protected API requests require:

```http
Authorization: Bearer <tenant-token>
```

## Local Installation

### Prerequisites

- Python 3.12 or later.
- Git.
- AWS CLI.
- Configured AWS credentials.
- Provisioned AWS infrastructure.

### Clone the Repository

```bash
git clone https://github.com/Aishna-246/CloudVault.git
cd CloudVault
```

### Windows Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
```

### Linux / macOS Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
cp .env.example .env
```

### Environment Configuration

Configure the `.env` file using your deployed AWS resource names.

```env
AWS_REGION=ap-southeast-2
AWS_PROFILE=cloudvault

RAW_BUCKET=<raw-bucket-name>
PROCESSED_BUCKET=<processed-bucket-name>
QUEUE_URL=<sqs-queue-url>

FILES_TABLE=<files-table-name>
USER_FILES_TABLE=<user-files-table-name>

TENANT_TOKENS={"alice":"<random-token>","bob":"<random-token>"}

CORS_ORIGINS=["http://localhost:5173"]

MAX_UPLOAD_BYTES=52428800
PROCESSING_TIMEOUT_SECONDS=60
```

Generate secure application tokens using:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Never commit `.env`, private keys or application authentication tokens to GitHub.

### Start the Backend

```bash
python -m uvicorn backend.main:app --reload --host localhost --port 5173
```

Open the [CloudVault Dashboard](http://localhost:5173).

### Start the Worker

Open another terminal, activate the virtual environment and run:

```bash
python -m worker
```

## AWS Cloud Deployment

The application has been deployed on Amazon EC2 using AWS CloudFormation.

The FastAPI backend and Python background worker run independently as systemd services.

### Access the Deployed Application

Authorized users can establish an SSH tunnel using their EC2 private key:

```bash
ssh -i "<private-key.pem>" -o ExitOnForwardFailure=yes -N -L 127.0.0.1:5173:127.0.0.1:8000 ubuntu@<EC2_PUBLIC_IP>
```

After the connection is established, open:

**Dashboard:** http://localhost:5173

**API Documentation:** http://localhost:5173/docs

The EC2 security group must permit SSH access from the authorized client's public IP address.

### Verify EC2 Services

```bash
sudo systemctl status cloudvault-api
sudo systemctl status cloudvault-worker
```

### View Application Logs

```bash
sudo journalctl -u cloudvault-api -f
```

```bash
sudo journalctl -u cloudvault-worker -f
```

The EC2 application uses its attached IAM role to obtain temporary AWS credentials automatically.

No permanent AWS access keys are required on the instance.

## Security Features

- Tenant-specific token authentication.
- Application-level tenant isolation.
- Private S3 buckets.
- Server-side storage encryption.
- Temporary presigned upload and download URLs.
- SHA-256 checksum verification.
- Conditional S3 uploads to prevent overwriting.
- Restricted SSH security group.
- Encrypted EBS storage.
- IAM role-based AWS authentication.
- IMDSv2 enforcement.
- Secure environment variable configuration.
- Processing size and execution time limits.

The application uses a lightweight demonstration authentication mechanism. Production deployment would require stronger identity management, public HTTPS infrastructure, monitoring and further security hardening.

## Testing and Demonstration

The following scenarios are used to demonstrate the working implementation:

- Upload an image and verify successful processing.
- Upload a PDF and verify watermarking.
- Upload an identical file and observe deduplication savings.
- Switch between tenants and verify file isolation.
- Download original and processed files.
- Inspect raw and processed S3 objects.
- Inspect metadata records in DynamoDB.
- Inspect SQS and dead-letter queue configuration.
- Verify application services running on EC2.

Automated tests can be executed using:

```bash
pytest -q
```

Code quality checks:

```bash
ruff check backend tests
ruff format --check backend tests
```

The test suite uses Moto to simulate AWS services locally.

## Project Structure

```text
CloudVault/
├── backend/
├── worker/
├── infra/
│   ├── core.yaml
│   ├── compute.yaml
│   ├── budget.yaml
│   └── README.md
├── tests/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements-dev.lock
├── implementation_plan.md
├── project_context.md
└── README.md
```

## Limitations and Future Enhancements

- Public HTTPS deployment with a custom domain.
- User registration and stronger identity management.
- Automatic scaling of background processing workers.
- CloudWatch dashboards and operational alarms.
- Additional supported file formats.
- Improved storage reconciliation.
- Automated lifecycle management for unused files.
- Malware detection before file processing.
- Production-grade cross-tenant deduplication, subject to secure proof-of-ownership mechanisms.

The current deployment uses a single EC2 instance and does not implement automatic scaling.

## References

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)
- [Amazon SQS Documentation](https://docs.aws.amazon.com/sqs/)
- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Acknowledgements and Contributions

This implementation is adapted from the original [CloudVault project](https://github.com/ParvPanwar/CloudVault).

Deployment and adaptation work for this implementation includes:

- Provisioning AWS infrastructure in a separate AWS account.
- Configuring EC2-based backend and worker hosting.
- Improving the security configuration of the compute template.
- Configuring secure SSH tunnel access.
- Configuring private runtime environment variables.
- Addressing Windows compatibility during local testing.
- Testing cloud-based file storage and asynchronous processing.

## Conclusion

CloudVault demonstrates the practical integration of cloud storage, compute, NoSQL databases, asynchronous message queuing, identity management and Infrastructure as Code.

The project illustrates how managed AWS services can be combined to implement a modular, secure and efficient cloud-based file processing application.
