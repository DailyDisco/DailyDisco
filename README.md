# Hi, I'm Diego

I'm a full-stack engineer and founder of Lumara Technologies in Dallas. I build products with React, TypeScript, Go, Python and PostgreSQL, from architecture and APIs through deployment and operations. I'm interested in senior and lead full-stack roles that also draw on my cloud and infrastructure experience.

I also build and run my own GPU inference systems. That work has led to three merged performance, concurrency, and reliability fixes in ExLlamaV3 and TabbyAPI.

[Portfolio](https://www.digitaldiego.xyz/) · [LinkedIn](https://www.linkedin.com/in/developerdiego/) · [Resume (1 page)](resume/Diego_Espino_Resume.pdf) · [Detailed resume (2 pages)](resume/Diego_Espino_Resume_Detailed.pdf) · [Email](mailto:diegoespinowork@gmail.com)

## Recent work

I began freelancing and consulting in 2021 and founded Lumara in 2025. I work as a Full Stack Engineer at DFW Software Consulting and Craft Digital through Lumara, with DFW as my primary engagement.

- **Full-stack delivery at DFW Software Consulting.** Architecture, data modeling and releases for a property platform serving 1,000+ units. Invoicing and reporting automation reduced daily administrative work from 3 hours to 1 hour per employee. I also led a five-developer team building a truck damage estimator with image analysis and VIN extraction.
- **Cloud migration at Craft Digital.** Migrated seven production lead-intake workflows from Kestra on AWS to n8n on Railway for Joshua Tree Experts. Built durable intake, reporting pipelines for 27 franchise locations plus corporate, and PostgreSQL dashboard readers with tenant-scoped access and consistent snapshots.
- **Backend and infrastructure for a confidential mixed reality platform.** FastAPI/PostgreSQL APIs, Redis-backed shared state, resumable event streaming, Cognito authentication, scoped permissions and Unity/C# contract checks. Defined development ElastiCache infrastructure with Terraform, private subnets and scoped network access.
- **Volunteer frontend work at Games For Love.** Next.js, TypeScript and accessible components for a nonprofit streaming and donation platform.

## Open source

- **[ExLlamaV3 #447](https://github.com/turboderp-org/exllamav3/pull/447), merged.** Multithreaded the AVX2 CPU all-reduce path for tensor-parallel inference. Cold prompt throughput improved **18%, from 1,238 to 1,458 tokens/second**, on my six-GPU benchmark. Decode speed was unchanged.
- **[ExLlamaV3 #448](https://github.com/turboderp-org/exllamav3/pull/448), merged.** Added opt-in fair scheduling (`fair_gen_rounds`, `fair_chunk_size`) between prompt ingestion and token generation. During a 33K-token concurrent ingest on six RTX 3090s, active streaming stayed at **24.8 tokens/second instead of dropping to 3.7** (max token pause dropped from 0.90 s to 0.50 s), trading longer background ingest (62 s vs 29 s) while keeping solo decode unchanged.
- **[TabbyAPI #493](https://github.com/theroyallab/tabbyAPI/pull/493), merged.** Fixed generator replacement after an engine error so the old generator's main-process host caches are released before the replacement is allocated. Added a regression test for object release.
- **Active upstream PRs:** [ExLlamaV3 #616](https://github.com/turboderp-org/exllamav3/pull/616) (empty TP CPU page-cache shard handling), [ExLlamaV3 #607](https://github.com/turboderp-org/exllamav3/pull/607) and [TabbyAPI #526](https://github.com/theroyallab/tabbyAPI/pull/526) (ExLlamaV3 LoRA support), and Hermes Agent ([#159347](https://github.com/NousResearch/hermes-agent/pull/159347), [#145397](https://github.com/NousResearch/hermes-agent/pull/145397), [#136021](https://github.com/NousResearch/hermes-agent/pull/136021)).

## Infrastructure I run

- **Local AI (9 GPUs, 240 GiB VRAM):** an eight-RTX-3090 workstation (192 GiB) running 1x `Qwen3.8-Flash-Next` via TabbyAPI + ExLlamaV3 (4 GPUs) and 2x `Inkling-2-Mini` worker instances via vLLM (4 GPUs), paired with a 1x `Inkling-2-Mini` long-context worker on an RTX A6000 (48 GiB) in Proxmox. Fronted by LiteLLM as a unified OpenAI-compatible gateway for coding agents across the fleet.
- **Homelab:** Proxmox VMs, Linux, Docker Compose and Caddy. I maintain provisioning scripts with Tailscale-only SSH, metrics and logs from first boot.
- **Developer tooling:** shared agent configuration across Linux, macOS and Windows, with preview, verification and rollback. A Go service with an embedded React frontend monitors scheduled automations.

## Selected projects

- **[React and Go SaaS starter](https://github.com/DailyDisco/react-golang-starter-kit):** React/TypeScript, Go/Chi and PostgreSQL, with multi-tenant access, authentication, Stripe billing, background jobs, tests, Docker deployment and observability. [Live demo](https://react-golang-starter-kit.vercel.app)
- **[Claude Code Settings GUI](https://github.com/Lumara-Technologies-LLC/claude-code-settings-gui):** TypeScript visual dashboard for managing Claude Code rules, skills, hooks, and agents.
- **[Claude Code setup](https://github.com/DailyDisco/claude-code-setup):** a public version of the rules, skills, hooks and agent workflows I use, with machine-specific configuration removed.
- **[Photography and videography portfolio](https://github.com/DailyDisco/photography-videography-portfolio-site):** galleries, bookings and Stripe payments with React and Go.

## How I work

I measure performance changes, test failure and recovery paths, and keep rollback practical. Data freshness, tenant boundaries and explicit failure states matter as much as the happy path.

**Tools:** React, Next.js, TypeScript, Go, Python/FastAPI, PostgreSQL, Redis, AWS, Railway, Terraform, Docker, GitHub Actions, LiteLLM, vLLM, n8n, dbt, Prometheus and Grafana.

**Certifications:** AWS Certified Developer - Associate and AWS Certified Cloud Practitioner.

I speak English and Spanish and I'm learning Japanese.
