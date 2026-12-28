# Onkar Deokate

Software Engineer at Amber | Backend and Full Stack Development | Go, Ruby on Rails, Node.js, PostgreSQL, Redis, Kafka

[LinkedIn](https://www.linkedin.com/in/onkardeokate/) | [Technical articles](https://dev.to/rakno) | [Contact](#contact)

## Summary

Software engineer working on payments, CRM, inventory and AI systems at Amber, a PE-backed student-housing marketplace serving 3M+ students. Full-time since March 2025. Backend-focused full stack experience with Ruby on Rails, Go, Node.js, PostgreSQL, Redis, React and TypeScript.

| | |
|---|---|
| **Current role** | Software Development Engineer, Amber (March 2025 to present) |
| **Location** | Pune, India |
| **Focus areas** | Payments, event-driven systems, PostgreSQL performance, applied AI (RAG, text-to-SQL, multi-agent systems) |
| **Main languages** | Go, Ruby, TypeScript, JavaScript, Python |
| **Education** | B.Tech, Computer and Communication Engineering, Manipal University Jaipur (2021 to 2025) |
| **Open to** | Backend and SDE roles: Pune, Mumbai, Hyderabad, remote, or relocation |

## Contents

- [Experience](#experience)
- [Projects](#projects)
- [AI SDLC](#ai-sdlc)
- [Technical skills](#technical-skills)
- [Articles](#articles)
- [Education and courses](#education-and-courses)
- [Recognition](#recognition)
- [Contact](#contact)

## Experience

### Software Development Engineer, Amber

March 2025 to present | Pune, India (hybrid)

Owns five areas from system design to production: payments, pre-sales CRM, VAS CRM, inventory and the AI platform.

- **Payments:** developed EasyTransfer, a cross-border payments product that generates INR 2 Cr+ (about $240K) a year. It includes an encrypted gateway client, signed webhooks, KYC-gated currency conversion and an 8-state payment lifecycle.
- **CRM and AI:** replaced a third-party CRM with a first-party CRM and an AI voice and WhatsApp qualification pipeline. Lead-to-booking conversion increased from 4% to 10%. The pipeline is idempotent across 12+ entry points.
- **AI platform:** developed hybrid search with pgvector and BM25, cross-encoder reranking, semantic caching, RAG for property questions, and a multi-agent recommendation engine used by sales teams.
- **API performance:** reduced core API latency from 6.7s to 450ms with composite PostgreSQL indexes, N+1 removal and Redis caching. Separately optimized 13 API endpoints by 42% on average.
- **Security:** introduced a per-country captcha on a Redis sliding window (100K+ requests a day), which stopped OTP flooding.
- **Inventory:** redesigned a fixed 3-level hierarchy into a runtime-configurable N-level model.
- **Campaign engine:** developed an event-driven system for email, WhatsApp, SMS and voice, with retries, rate limiting and quiet hours.
- **Frontend:** reduced the main create-form path from 1,534ms to 168ms with hover-based route preloading.

### Internships

| Role | Company | Period | Work |
|---|---|---|---|
| SDE Intern | Nissan Digital India | Sep to Oct 2024 | React and JavaScript portal work, Excel-to-visualization tooling, Docker, Jenkins CI/CD |
| Cloud Infrastructure and Security Intern | Celebal Technologies | Jun to Aug 2024 | Azure hub-and-spoke networking, DNS forwarding, Azure Firewall routing, SSL offloading |
| AWS Cloud Intern | Pratinik Infotech | May to Jul 2024 | Serverless RAG chatbot on Amazon Bedrock with Lambda, API Gateway and Kendra, based on an AWS workshop |
| Networking Intern | CJSC Babilon-Mobile | Jun to Aug 2023 | SMPP protocol implementation and simulation for telecom messaging |

## Projects

### [ParkEase](https://github.com/Deonkar/parkease)

Peer-to-peer parking marketplace for India with driver, owner, valet, washer and admin roles. Solo project, developed with Claude Code as the AI coding agent (see [AI SDLC](#ai-sdlc)).

- **Stack:** TypeScript, NestJS, PostgreSQL, PostGIS, Drizzle, pg-boss, React Native (Expo), Turborepo
- **Scope:** 5 apps, 130 HTTP routes, 52 mobile screens, about 86K lines of code
- **Concurrency:** a PostgreSQL exclusion constraint prevents double-booking. In the load test, 100 drivers racing for 10 slots produce exactly 10 bookings.
- **Payments:** double-entry ledger in integer paise with a transactional outbox
- **Performance:** search p95 under 200ms across 10,000 spaces; admin dashboard p95 reduced from 9.8s to 213ms
- **Tests:** 3,246 unit and 1,080 integration tests, plus Playwright end-to-end tests
- **Demo:** [app](https://parkease-app-six.vercel.app) | [admin panel](https://parkease-admin.vercel.app) | [website](https://parkease-web-navy.vercel.app)

### [Aria](https://github.com/Deonkar/Aria)

Student-housing CRM with an assistant that answers plain-English questions by generating and running read-only SQL on a live PostgreSQL database.

- **Stack:** Go (Chi, gRPC, SSE), PostgreSQL, pgvector, Redis, GPT-4o, Next.js
- **Safety:** the model sees schema metadata only, and generated SQL runs through a read-only execution path
- **Performance:** 1,223 requests per second at a p99 of 22.5ms with 50 concurrent users (k6)

### [TxFlow](https://github.com/Deonkar/txFlow)

Event-driven payment orchestrator. One payment request produces a single Kafka event, which five independent consumer groups process: fraud, wallet, notifications, audit and analytics.

- **Stack:** Python, FastAPI, Kafka (Redpanda), PostgreSQL, Redis, Next.js, Docker Compose
- **Reliability:** per-consumer retries, Redis-backed deduplication and a dead-letter queue with its own handler service

### [Paylane support agent](https://github.com/Deonkar/paylane-support-agent)

AI support agent for a fictional fintech app that follows a refund and verification policy, including when a customer pushes back or attempts prompt injection.

- **Stack:** TypeScript, Gemini, Jev
- **Design:** code enforces every checkable rule at the tool boundary, before the mock payments API is called
- **Evaluation:** 12 conversations run 3 times each. All 228 code checks passed; reply tone is a documented weakness. [Evaluation report](https://deonkar.github.io/paylane-support-agent/#/report)

### [FlowForge](https://github.com/Deonkar/FlowForge)

Visual AI workflow builder with a drag-and-drop canvas and TypeScript code export. Based on the AI Workflow Builder template and Workflow DevKit.

- **Stack:** Next.js, TypeScript, React Flow, PostgreSQL, Drizzle

### Company/OS (in development)

AI operating layer that connects to an existing CRM, with a business knowledge graph and layered memory. Python and FastAPI backend.

## AI SDLC

A development process for personal projects in which AI coding agents do the work in fixed steps, and nothing merges until every step has passed or been explicitly skipped. It runs on Claude Code using custom skills, hooks and a step-tracker plugin.

<img src="assets/ai-sdlc.svg" width="560" alt="AI SDLC diagram with 17 steps in five stages: plan, build, pre-PR gate, merge and after. Requirement, design, API contract and test cases need approval, the security audit blocks the pull request, and merge needs human approval.">

| Stage | Steps | What has to be true to move on |
|---|---|---|
| **Plan** | Scope, requirement, design, API contract, test cases | Each document is approved before the next one starts. Test cases are written before code, and each endpoint, form and page has at least one negative case. |
| **Build** | Failing tests first, then code; local checks | Build, typecheck, lint and tests pass, and each scenario is run for real with its output recorded. |
| **Pre-PR gate** | Review by a fresh AI agent, live scenario tests, docs, lint, security audit | The reviewer is never the agent that wrote the code. A hook blocks the pull request until a security pass is recorded for that exact commit. |
| **Merge** | Pull request and CI, preview deploy test, final review, merge | CI is green, the preview deployment is tested, and a human approves the merge. |
| **After** | Post-deploy check, lessons recorded | Runtime errors and logs are checked, and new findings are added to the project rules for later work. |

Two shorter lanes cover smaller work: **quickfix**, for small changes with a known cause, and **debug**, which needs evidence of the cause before any fix. The pre-PR gate is adapted from the open-source [no-mistakes](https://github.com/kunchenguid/no-mistakes) project.

**Example:** ParkEase was developed with an earlier version of this process, using task specs, a pre-PR gate and CI. The pull request below merged with all 10 checks passing across web, mobile, worker, admin, API and security.

[<img src="assets/parkease-pr-checks.png" width="720" alt="GitHub checks page for ParkEase pull request 32, merged, with 10 checks passing in the web, mobile, worker, admin, api and security workflows">](https://github.com/Deonkar/parkease/pull/32/checks)

## Technical skills

| Area | Technologies |
|---|---|
| **Languages** | Go, Ruby, TypeScript, JavaScript, Python, Java, SQL, PL/pgSQL, Bash, HTML, CSS |
| **Backend** | Ruby on Rails, Node.js, NestJS, Express, Fastify, FastAPI, Pydantic, Chi, gRPC, REST, SSE, WebSockets, Socket.IO, Sidekiq, Resque, Shoryuken, pg-boss |
| **Architecture** | Distributed systems, microservices, event-driven design, transactional outbox, idempotency, caching, system design |
| **Data** | PostgreSQL, PostGIS, pgvector, Redis, Kafka, Redpanda, MongoDB, Mongoose, MySQL, Drizzle ORM, query tuning |
| **AI** | RAG, hybrid search, BM25, cross-encoder reranking, semantic caching, multi-agent systems, text-to-SQL, LLM tool calling, LLM evaluation, GPT-4o, Gemini, Jev, Amazon Bedrock, Amazon Kendra, Claude Code |
| **Frontend** | React, Next.js, TanStack Router, TanStack Query, TanStack Form, React Hook Form, Vite, Webpack, Zod, Tailwind CSS, Ant Design, Radix UI, Material UI, React Flow, Recharts, MapLibre, MDX |
| **Mobile** | React Native, Expo, Expo Router, Reanimated, FlashList, Firebase Authentication, push notifications |
| **Cloud and DevOps** | AWS (SQS, S3, RDS, EC2, Lambda, API Gateway, Amplify, SAM), Azure, Vercel, Render, Docker, Docker Compose, Kubernetes, ArgoCD, Jenkins, GitHub Actions, Turborepo, pnpm |
| **Payments and integrations** | Razorpay, EasyTransfer, Twilio, Plivo, WhatsApp, Cloudinary |
| **Testing** | RSpec, Minitest, Jest, Vitest, Playwright, React Testing Library, Testcontainers, fast-check, axe-core, Lighthouse CI, k6 |
| **Monitoring and security** | Datadog APM, OpenTelemetry, Prometheus, Loki, Sentry, gitleaks |
| **Also used in coursework and smaller projects** | C, C++, PHP, PowerShell, SCSS, Django, EJS, Passport.js |

Currently learning: CQRS and event sourcing, cloud-native architecture, and advanced PostgreSQL query planning.

## Articles

50+ technical articles on [dev.to/rakno](https://dev.to/rakno). Selected:

- [Postgres Won't Let Me Double-Book a Parking Slot: Exclusion Constraints in Practice](https://dev.to/rakno/postgres-wont-let-me-double-book-a-parking-slot-exclusion-constraints-in-practice-4aa5)
- [At-Least-Once Means "Sometimes Twice": Idempotent Kafka Consumers With Redis and Postgres](https://dev.to/rakno/at-least-once-means-sometimes-twice-idempotent-kafka-consumers-with-redis-and-postgres-48ag)
- [Money in a Parking App: Paise, Basis Points and a Ledger Postgres Won't Let You Edit](https://dev.to/rakno/money-in-a-parking-app-paise-basis-points-and-a-ledger-postgres-wont-let-you-edit-42ed)
- [200 admins opened the dashboard at once. It took 9.8 seconds.](https://dev.to/rakno/200-admins-opened-the-dashboard-at-once-it-took-98-seconds-12g6)
- [Your eval set is the product. The prompt is just this week's implementation.](https://dev.to/rakno/your-eval-set-is-the-product-the-prompt-is-just-this-weeks-implementation-34fi)

## Education and courses

**B.Tech, Computer and Communication Engineering**, Manipal University Jaipur, 2021 to 2025, CGPA 8.44

Courses and certificates: Google Professional Cloud Security Engineer (Udemy course), AWS Certified Security Specialty (Udemy course), Oracle Cloud Infrastructure Foundations I (Oracle).

## Recognition

- Ace of Amber: H1 2026 and H2 2026
- Performer of the Quarter (Pinnacle Award), Amber: Q2 2026 and Q3 2026
- Ranked #1 on Amber's engineering team for delivery and defect metrics

## Contact

- Email: onkardeokate@gmail.com
- LinkedIn: [linkedin.com/in/onkardeokate](https://www.linkedin.com/in/onkardeokate/)
- Articles: [dev.to/rakno](https://dev.to/rakno)
- Languages: English, Hindi, Marathi
