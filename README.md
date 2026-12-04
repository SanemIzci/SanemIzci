<div align="center">
  <h1 align="center">Hi there, I'm Sanem İzci 👋</h1>
  <p align="center">
    <strong>Full-Stack & AI Engineer</strong>
  </p>
  <p align="center">
    Building end-to-end web platforms, event-driven backends, and grounded AI systems.
  </p>

  <p align="center">
    <a href="https://linkedin.com/in/sanem-izci" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:sanemizcii@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
    <a href="https://github.com/SanemIzci"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  </p>
</div>

---

### What I Focus On

- **Full-Stack & Distributed Architectures:** Multi-tenant Java / Spring Boot & NestJS backends, Kafka event pipelines, idempotency, retry/DLQ patterns, and modern React / Next.js TypeScript clients.
- **Grounded AI Engineering:** Pairing semantic retrieval (`pgvector`, FAISS) with deterministic SQL tool calling and entity resolution so LLM outputs remain accurate and verifiable.
- **Developer & Agent Tooling:** Building lightweight MCP servers, clean API contracts, and automated test suites across the stack.

---

### Selected Projects

#### LearnIQ — Multi-Tenant EdTech SaaS & Hybrid RAG
[Backend](https://github.com/SanemIzci/LearnIQ-backend) · [Frontend](https://github.com/SanemIzci/LearnIQ-frontend)
- **Distributed Backend:** 6-module Spring Boot 3.3 architecture (`gateway`, `auth`, `exam`, `notification`, `ai`, `common`) with schema-per-tenant PostgreSQL isolation, Flyway migrations, centralized JWT/RBAC, and async Kafka → S3 reporting.
- **Hybrid RAG & Dynamic Filtering:** Combines pre-filtered `pgvector` HNSW search (`gemini-embedding-001`) with 6 server-locked SQL tools and Turkish-aware pre-LLM entity resolution to prevent numeric hallucinations.
- **Full-Stack Client:** Role-isolated React 18 + TypeScript app (TanStack Query, Redux Toolkit, 104 Vitest/RTL tests) featuring a unified AI assistant workspace, classroom analytics, and printable A4 scorecards.

#### [github-contrib-check-mcp](https://github.com/SanemIzci/github-contrib-check-mcp)
- Read-only Model Context Protocol (MCP) server runnable via `npx` for Claude Desktop, Cursor, and OpenCode.
- Provides 4 compact, token-efficient tools including file-level PR conflict detection (`find_prs_by_file`) to catch overlapping work before writing code.

#### [Notification Control Center (NCC)](https://github.com/SanemIzci/notification-control-center)
- High-throughput Email/SMS/Push notification platform built with NestJS, Prisma, Apache Kafka (`<20ms` ingestion, `202 Accepted`), idempotency protection, Redis/BullMQ exponential backoff retries, and DLQ containment.
- Includes a real-time Server-Sent Events (SSE) monitoring dashboard built with Next.js App Router and Tailwind CSS v4.

#### [DERMA-TECH](https://github.com/SanemIzci/DERMA-TECH)
- AI-powered cosmetic ingredient analysis and skin diagnostic pipeline combining PaddleOCR + fuzzy matching against 30,000+ EU COSING ingredients, MobileNetV2 CNN classification, and a FAISS + Sentence Transformers RAG chatbot.

---

### Tech Stack

<div align="center">

| Area | Technologies |
| :--- | :--- |
| **Frontend** | React, Next.js (App Router), TypeScript, Vite, TanStack Query, Redux Toolkit, Tailwind CSS |
| **Backend & Microservices** | Java 21, Spring Boot 3, Spring Cloud Gateway, Spring AI, NestJS, Node.js |
| **AI & Agent Tooling** | Hybrid RAG (`pgvector`, FAISS), LLM Tool Calling, MCP, Python, TensorFlow/Keras, PaddleOCR |
| **Data & Messaging** | PostgreSQL 16 (`pgvector`), Apache Kafka, Redis, BullMQ, MongoDB, Hibernate, Prisma, Flyway |
| **Infrastructure & Testing** | Docker, Docker Compose, AWS S3 / LocalStack, GitHub Actions, Vitest, Jest, React Testing Library |

</div>

---

<div align="center">
  <sub>Sanem İzci · <a href="https://github.com/SanemIzci">@SanemIzci</a></sub>
</div>
