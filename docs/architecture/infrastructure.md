
# Infrastructure Architecture

## 1. Overview

The Enterprise Production RAG platform follows a
local-first, containerized infrastructure architecture.

Docker Compose will orchestrate the application,
background processing services and supporting databases.

The architecture separates API request handling,
document ingestion, retrieval and persistent storage.

## 2. Application Services

### 2.1 FastAPI

Responsibilities:
- Expose document APIs.
- Expose query APIs.
- Validate requests.
- Manage application-level authentication.
- Publish ingestion jobs.
- Return processing status.
- Coordinate retrieval and generation.

### 2.2 Background Worker

Technology: Celery

Responsibilities:
- Process ingestion jobs.
- Parse documents.
- Clean extracted content.
- Generate chunks.
- Generate embeddings.
- Index document chunks.
- Update document processing status.
- Handle retries and failures.

### 2.3 Message Broker

Technology: RabbitMQ

Responsibilities:
- Receive ingestion job messages.
- Deliver jobs to workers.
- Support asynchronous processing.
- Handle message acknowledgements.

PostgreSQL remains the authoritative record
for document and job lifecycle states.

## 3. Storage Infrastructure

### 3.1 PostgreSQL

Responsibilities:
- Document metadata.
- Document versions.
- Ingestion job records.
- Processing status.
- User and access-control metadata.
- Audit records.

### 3.2 Milvus

Responsibilities:
- Store vector embeddings.
- Perform vector similarity search.
- Support metadata-filtered retrieval.

Milvus Standalone requires supporting infrastructure
such as etcd and object storage.

### 3.3 MinIO

Responsibilities:
- Store original uploaded documents.
- Provide S3-compatible object storage.
- Separate raw documents from indexed representations.

Milvus internal storage must be distinguished
from application document storage.

## 4. External Services

### LLM Provider

The application will communicate with an external
LLM API through HTTPS.

API credentials must be supplied through
environment-based secret configuration.

## 5. Service Communication

- Client to FastAPI: HTTP.
- FastAPI to PostgreSQL: Database connection.
- FastAPI to RabbitMQ: Message publishing.
- Worker to RabbitMQ: Message consumption.
- Worker to PostgreSQL: Database connection.
- Worker to MinIO: S3-compatible API.
- Worker to Milvus: Milvus client.
- Application to LLM provider: HTTPS.

## 6. Containerization

Docker Compose will orchestrate local services.

The application and infrastructure will be separated
into independent containers where appropriate.

Persistent volumes will protect database and
object-storage data from container replacement.

## 7. Reliability

- Health checks.
- Database persistence.
- Message acknowledgement.
- Retry handling.
- Job failure tracking.
- Idempotent ingestion.
- Index reconciliation.
- Controlled worker concurrency.

## 8. Security

- Environment-based secrets.
- Private internal service networking.
- API authentication.
- Document-level authorization.
- Restricted external service access.
- Secure handling of uploaded documents.

## 9. Observability

The infrastructure should expose:

- Application logs.
- Worker processing logs.
- Database health.
- Queue depth.
- Job processing duration.
- API latency.
- Retrieval latency.
- External LLM latency and usage.

## 10. Deployment Evolution

Initial deployment:
Local Docker Compose.

Future deployment:
Cloud infrastructure with independently scalable
application, worker, storage and database components.

The architecture should minimize dependencies
on local filesystem paths and machine-specific
configuration.

## 11. Design Principle

Infrastructure components must remain modular,
persistent, observable and independently manageable.
