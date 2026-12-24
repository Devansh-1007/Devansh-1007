# Devansh Choudhary

[![Backend systems in C# and SQL Server; AI services in Python. C#/.NET, ASP.NET Core, SQL Server, Python/FastAPI, LLM, RAG.](banner.png)](https://devansh-1007.github.io)

Software engineer (SDE II) building backend systems in **C#, ASP.NET Core and SQL Server** and AI services in **Python/FastAPI**. At Sciforn Solutions, a B2B product company, since Aug 2025: payments, lending, HR-tech and AI features. B.Tech, IIT (BHU) Varanasi, 2025.

[Portfolio](https://devansh-1007.github.io) · [LinkedIn](https://www.linkedin.com/in/devansh-choudhary1007)

## Work highlights

My work code is private; this is what I built there.

- **Ask AI integration:** integrated a natural-language reporting API into a C#/.NET lending platform that its clients use daily, and built the tenant-aware SQL executor behind its NL-to-SQL feature.
- **ATS AI backend** in Python/FastAPI: resume parsing, LLM fit scores on 5 weighted dimensions, ChromaDB semantic search.
- **Payments platform** (demo stage, bank sandboxes): bank connectors that never send a payment twice (write before send, idempotency keys, a timeout triggers a status query, never a resend); a reconciliation engine for MT940/MT942 and camt that matched 8,900 of 10,000 synthetic lines in about 2 s with zero false matches; a sliding-window rate limiter for the partner API.
- **Trade compliance**, since SDE II: sanctions screening for ship-to parties, carriers and vessels, and export checks made race-safe with SQL Server app locks.

## Projects

- **[loglet](https://github.com/Devansh-1007/loglet):** Kafka-style message broker in dependency-free Java 21. Segmented append-only log, sparse offset index, CRC32C crash recovery, zero-copy reads, group commit. 1.79M records/s produce and 7.39M/s consume in local benchmarks; 59 tests, including a kill -9 crash test.
- **[CertifyAI](https://github.com/Devansh-1007/certifyai):** live multi-tenant SaaS ([certifyai-app.vercel.app](https://certifyai-app.vercel.app)). An LLM agent designs certificate templates from natural language, gated by a 30-prompt eval harness in GitHub Actions CI; HMAC-signed QR verification; 91 pytest tests.

## Stack

C# · .NET · ASP.NET Core · Blazor · SQL Server · Dapper · Python · FastAPI · Flask · Java · React · TypeScript · LLM agents · RAG · ChromaDB · Docker · GitHub Actions · Git
