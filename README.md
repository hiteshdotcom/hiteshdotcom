# Hitesh Pal

**AI-native Tech Lead** · Senior Full Stack Engineer & IT Head at [Dukaan Dost](https://dukaandost.in/) · Mumbai, India

I hired and lead a 6-member engineering team, and I build AI products and B2B ERP systems that run in production.

[Portfolio](https://hiteshpal.com) · [LinkedIn](https://www.linkedin.com/in/pal-hitesh/)

## Recent projects

### Baithak: AI meeting intelligence for Hinglish meetings

**[Open the live app](https://baithak-production-0f71.up.railway.app)** · Solo build · Code is private

Turns in-person Hindi-English meetings into speaker-labelled transcripts, summaries and a living project document.

- **Recording that survives network drops:** 15-second audio chunks are buffered on the device and uploaded idempotently, then go through a job queue with retries.
- **Every AI claim has a source:** each claim must cite a transcript segment, and uncited claims are dropped.
- **Speaker recognition on the server:** a speaker named once is recognised in later meetings, and voiceprints never leave the server.
- **Hybrid search:** vector and full-text search answer typed or spoken questions from the transcript only.

`TypeScript` `Node.js` `React` `PostgreSQL / pgvector` `Claude API` `Sarvam ASR` `WavLM` `AWS S3` `Docker` `Kotlin`

### Bill to Relationship: AI customer win-back

**[Open the live app](https://app-production-02ee05b5.up.railway.app/)** · Demo runs on synthetic data · Code is private

Turns retail, café and restaurant bills into repeat visits.

- **Ask your sales data in plain English:** each answer runs a read-only SQL query, and its numbers are checked against the returned rows.
- **Rules decide who, AI decides what to say:** fixed churn rules flag customers, and Claude drafts an offer within the shop's approved limits.
- **A person approves every offer:** nothing reaches the e-bill without approval, and phone numbers never reach the model.
- **Tested against the live model:** passes 50 of 50 checks in its evaluation suite.

`Next.js` `React` `SQL` `Claude API` `Three.js` `Railway`

## At work: Dukaan Dost ERP

- Architected a B2B textile ERP with React 18, Node.js/TypeScript, RabbitMQ microservices and 120+ MongoDB models.
- Led the AWS migration: 3× API performance, and page loads down from 60s to 5s.
- Built an OCR pipeline with GPT-4 Vision and Claude that removed about 90% of manual data entry from handwritten packing lists.
- Built a two-way TallyPrime sync, GST order-to-cash automation, and HRMS with Indian payroll.

## Experience

| Company | Role | Dates |
|---|---|---|
| Dukaan Dost, Mumbai | Senior Full Stack Engineer & IT Head | Aug 2023 – Present |
| Priyam Innovations, Bangalore | Software Engineer | Jan 2022 – Jul 2023 |
| Roxiler Systems, Pune | Software Engineer Intern | Jun 2021 – Dec 2021 |

## Tech stack

| Area | Tools |
|---|---|
| Languages and frameworks | TypeScript, JavaScript, React, Next.js, Node.js, NestJS, Express, FastAPI, Kotlin |
| AI | Anthropic Claude, OpenAI GPT-4 Vision, Whisper, Sarvam ASR, WavLM, pgvector, n8n |
| Data | MongoDB, PostgreSQL, MySQL, Redis, SQLite, TypeORM, Prisma |
| Messaging | RabbitMQ, BullMQ, Socket.IO, Server-Sent Events |
| Cloud and DevOps | AWS, Docker, Kubernetes, Terraform, GitHub Actions, GitLab CI, Nginx, Railway |
