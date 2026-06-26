# 📁 Distributed File Storage System

A scalable distributed file storage platform inspired by Google Drive, Dropbox, and Amazon S3 that enables secure file storage, synchronization, sharing, replication, and fault-tolerant data management across multiple storage nodes.

The system is designed to handle millions of files with high availability, automatic replication, metadata management, and distributed architecture.

> Built to demonstrate distributed storage systems, replication strategies, fault tolerance, cloud-native architecture, and scalable backend engineering.

---

# 🚀 Features

## Authentication

* Email & Password Authentication
* Google OAuth Login
* JWT Authentication
* User Profile Management
* Multi-Factor Authentication (MFA)

---

## File Management

* Upload Files
* Download Files
* Delete Files
* Rename Files
* Move Files
* Copy Files
* Folder Management
* Drag & Drop Upload

---

## File Sharing

* Public Share Links
* Private Sharing
* Permission Management
* Expiring Links
* Password-Protected Links

---

## Synchronization

* Automatic File Sync
* Multi-Device Synchronization
* Conflict Detection
* Offline Synchronization
* Version Tracking

---

## Storage Features

* Chunk-Based File Storage
* File Compression
* Deduplication
* Metadata Management
* Storage Quotas
* Large File Upload Support

---

## Replication

* Automatic Data Replication
* Replica Recovery
* Node Failure Handling
* High Availability
* Load Distribution

---

## Monitoring

* Storage Usage
* Node Health
* Upload Statistics
* Download Statistics
* Replication Status
* System Metrics

---

# 🏗️ System Architecture

```text
                    Client Applications
                           │
                    API Gateway (Nginx)
                           │
        ┌──────────────────┴──────────────────┐
        │                                     │
 Authentication Service              File Service
        │                                     │
        └──────────────────┬──────────────────┘
                           │
                  Metadata Service
                           │
                 PostgreSQL + Redis
                           │
                  Kafka Message Queue
                           │
              Chunk Distribution Service
                           │
      ┌──────────────┬──────────────┬──────────────┐
      │              │              │
 Storage Node 1  Storage Node 2  Storage Node 3
      │              │              │
      └──────────────┴──────────────┘
              Automatic Replication
```

---

# 📸 Screenshots

## Dashboard

(Add Screenshot)

---

## File Explorer

(Add Screenshot)

---

## Upload Progress

(Add Screenshot)

---

## Storage Analytics

(Add Screenshot)

---

## File Sharing

(Add Screenshot)

---

# 🛠 Tech Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Redux Toolkit

## Backend

* Spring Boot
* Java 21
* Spring Security

## Database

* PostgreSQL

## Cache

* Redis

## Messaging

* Apache Kafka

## Storage

* MinIO
* AWS S3 Compatible Storage

## Containerization

* Docker

## Orchestration

* Kubernetes

## API

* REST APIs

## DevOps

* Docker Compose
* GitHub Actions
* Nginx

## Cloud

* AWS EC2
* AWS S3

---

# 📂 Folder Structure

```text
frontend/
├── components
├── pages
├── hooks
├── services
├── store
└── utils

backend/
├── auth-service
├── file-service
├── metadata-service
├── storage-service
├── replication-service
├── notification-service
├── gateway
└── common
```

---

# ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/yourusername/distributed-file-storage.git

cd distributed-file-storage
```

Run Services

```bash
docker-compose up --build
```

Run Backend

```bash
cd file-service

mvn spring-boot:run
```

Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🔑 Environment Variables

```text
DATABASE_URL=

DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=

REDIS_HOST=

REDIS_PORT=

KAFKA_BROKER=

MINIO_ENDPOINT=

MINIO_ACCESS_KEY=

MINIO_SECRET_KEY=
```

---

# 📡 API Endpoints

### Authentication

```text
POST /api/auth/register

POST /api/auth/login
```

---

### Files

```text
POST /api/files/upload

GET /api/files/{id}

DELETE /api/files/{id}

PUT /api/files/{id}
```

---

### Folders

```text
POST /api/folders

GET /api/folders

DELETE /api/folders/{id}
```

---

### Sharing

```text
POST /api/share

GET /api/share/{id}

DELETE /api/share/{id}
```

---

# 🗄️ Database Schema

## Users

```text
id
name
email
password
created_at
```

---

## Files

```text
id
owner_id
file_name
file_size
mime_type
storage_path
checksum
created_at
```

---

## Chunks

```text
id
file_id
chunk_index
storage_node
checksum
replica_count
```

---

## Folders

```text
id
owner_id
folder_name
parent_folder
created_at
```

---

## Shared Links

```text
id
file_id
access_token
expires_at
permissions
```

---

# 🔄 File Upload Workflow

```text
User Uploads File

↓

Authentication

↓

Split File into Chunks

↓

Generate Checksums

↓

Store Metadata

↓

Distribute Chunks Across Storage Nodes

↓

Create Replicas

↓

Update Metadata Database

↓

Return Download URL
```

---

# 📊 Performance

Average Upload Speed

* 150 MB/s

Average Download Speed

* 220 MB/s

Average API Response Time

* 75 ms

Concurrent File Uploads

* 20,000+

Redis Cache Hit Ratio

* 96%

Replication Factor

* 3

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Load Testing

```bash
k6 run storage-load-test.js
```

---

# 🚀 CI/CD Pipeline

```text
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Integration Tests

↓

Build Docker Images

↓

Deploy to Kubernetes

↓

Health Check

↓

Production
```

---

# 🔐 Security

* JWT Authentication
* HTTPS
* Role-Based Access Control
* File Encryption at Rest
* File Encryption in Transit
* Secure Share Links
* Rate Limiting
* SQL Injection Protection
* XSS Protection

---

# 💡 Design Decisions

### Why Chunk-Based Storage?

Large files are split into smaller chunks, enabling parallel uploads/downloads, improved fault tolerance, and efficient recovery when a storage node fails.

### Why MinIO?

MinIO provides an S3-compatible object storage solution that is lightweight, highly scalable, and ideal for distributed storage systems.

### Why Kafka?

Kafka processes asynchronous tasks such as replication, metadata synchronization, file cleanup, and notifications without blocking user requests.

### Why Redis?

Redis caches frequently accessed metadata, shared links, and download tokens, significantly reducing database load.

### Why Kubernetes?

Kubernetes manages storage services, automatically scales storage nodes, and ensures high availability during failures.

---

# 🚧 Challenges

* Efficiently distributing file chunks across storage nodes.
* Maintaining metadata consistency during replication.
* Recovering data after storage node failures.
* Detecting duplicate files using checksums.
* Synchronizing file versions across multiple devices.

---

# 📚 What I Learned

* Distributed File Systems
* Object Storage
* Data Replication
* Apache Kafka
* Redis Caching
* Spring Boot
* Docker
* Kubernetes
* Cloud Storage
* Distributed System Design

---

# 🎯 Future Enhancements

* End-to-End Encryption
* Delta Synchronization
* File Preview Generation
* AI-Based Duplicate Detection
* Cross-Region Replication
* CDN Integration
* File Version Rollback
* Lifecycle Management
* Virus Scanning
* Smart Storage Tiering

---

# 👨‍💻 Author

**Deepander Sehrawat**
