<div align="center">

  <img src="assets/hero.svg" width="100%" alt="Mohammadamin — Senior Python / AI Backend Engineer" />

  <br><br>

  [![Email](https://img.shields.io/badge/Email-amin.albooyeh%40gmail.com-333333?style=flat-square&logo=gmail&logoColor=white)](mailto:amin.albooyeh@gmail.com)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Amin%20Albooyeh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amin-albooyeh-95a541176/)
  [![Portfolio](https://img.shields.io/badge/Portfolio-View_site-333333?style=flat-square&logo=vercel&logoColor=white)](https://showcase-website-cql3.vercel.app/)

  </div>

  <br>

  <img src="assets/achievements.svg" width="100%" alt="10+ years shipping production systems, 5 Python packages published, 2 Rust crates published, 2 VS Code extensions published, Android apps shipped on Google Play />

  ---

  ## Highlights

  - **Tech lead of a 5-engineer team** at Quera (one of the largest EdTech platforms in Iran), Jul 2024–Dec 2025 — ran weekly architecture reviews, served as primary code reviewer, and introduced PR conventions that significantly reduced post-merge regressions.
  - - **Architected an async task pipeline** (FastAPI + Celery + RabbitMQ) processing high-volume background jobs, decoupling ingestion from execution and eliminating blocking bottlenecks under concurrent load.
    - - **Reduced read latency under peak traffic** by tuning PostgreSQL query plans and Redis caching, and deployed platform-wide Elasticsearch search.
      - - **Owned cloud infrastructure** on AWS and DigitalOcean — containerized all services, orchestrated with Kubernetes, automated deployments via GitHub Actions and GitLab CI with zero manual release steps, and set up Prometheus/Grafana monitoring.
       
        - ---

        ## Open Source Contributions

        - [esploro-group/regulus](https://github.com/esploro-group/regulus) (Java): [locale-safe LLM resilience presets](https://github.com/esploro-group/regulus/pull/364), [outbox race condition fix](https://github.com/esploro-group/regulus/pull/367), [gateway region resolver for data residency](https://github.com/esploro-group/regulus/pull/374), [gateway region checks and auditing](https://github.com/esploro-group/regulus/pull/379)
        - - [zed-industries/zed](https://github.com/zed-industries/zed) (Rust): [vim focus navigation in the git panel](https://github.com/zed-industries/zed/pull/68541)
          - - [datalife-ehealth/datalife-datalake-core](https://github.com/datalife-ehealth/datalife-datalake-core) (Python): [OTP-scoped audit event query](https://github.com/datalife-ehealth/datalife-datalake-core/pull/24), [Merkle audit chain verification](https://github.com/datalife-ehealth/datalife-datalake-core/pull/25)
            - - [spring-check](https://github.com/Siddardha-CH/spring-check) (Java): assigned to [a clear error for missing folders](https://github.com/Siddardha-CH/spring-check/issues/27)
              - - [Oppia](https://github.com/oppia/oppia) (Python): [snapshot model validations](https://github.com/oppia/oppia/issues/8372) (approach confirmed by a maintainer) and [language constants analysis](https://github.com/oppia/oppia/issues/15559)
               
                - ---

                ## Featured Projects

                <a href="https://github.com/MohammadaminAlbooyeh/fastapi_mcp_agent_service"><img src="assets/card-agent.svg" width="100%" alt="fastapi_mcp_agent_service" /></a>

                <a href="https://pypi.org/project/steplot/"><img src="assets/card-steplot.svg" width="100%" alt="steplot" /></a>

                <a href="https://github.com/MohammadaminAlbooyeh/scalable-ecommerce-platform"><img src="assets/card-ecommerce.svg" width="100%" alt="scalable-ecommerce-platform" /></a>

                <a href="https://github.com/MohammadaminAlbooyeh/sagacore-rs"><img src="assets/card-sagacore.svg" width="100%" alt="sagacore-rs" /></a>

                <a href="https://github.com/MohammadaminAlbooyeh/nova-agent"><img src="assets/card-nova.svg" width="100%" alt="nova-agent" /></a>

                <details>
                  <summary><b>More projects</b>b></summary>summary>
                
                <br>
                
                **Distributed systems & real-time**
                - [microservices_orchestrator](https://github.com/MohammadaminAlbooyeh/microservices_orchestrator) — Lightweight orchestration platform for deploying and scaling services across a cluster — rolling / blue-green / canary deploys, etcd service discovery
                - - [order-service](https://github.com/MohammadaminAlbooyeh/order-service) — Order lifecycle microservice: Kafka saga orchestration with compensation, transactional outbox, idempotent consumers, dead-letter topics
                  - - [rate-limiter-service](https://github.com/MohammadaminAlbooyeh/rate-limiter-service) — Multi-tenant rate-limiting microservice with 5 algorithms (Token Bucket, Sliding Window, Leaky Bucket…) on Redis + atomic Lua scripts, exposed as a REST API
                    - - [streaming-data-processor](https://github.com/MohammadaminAlbooyeh/streaming-data-processor) — Kafka event streaming pipeline: parallel consumer groups for enrichment, windowed aggregation, fraud detection, WebSocket dashboard
                      - - [real_time_analytics_dashboard](https://github.com/MohammadaminAlbooyeh/real_time_analytics_dashboard) — Real-time analytics dashboard: WebSocket metric streaming, time-series analytics (TimescaleDB), custom alert rules, multi-dashboard management
                        - - [distributed_task_queue](https://github.com/MohammadaminAlbooyeh/distributed_task_queue) — Distributed task queue with async workers, priority queues, automatic retries, and fault isolation
                          -
                          - **AI / Agents**
                          - - 🧩 [multi-agent-system](https://github.com/MohammadaminAlbooyeh/multi-agent-system) — MARES: 5 specialized LLM agents (Planner, Research, Execution, Critic, Synthesizer) via a DAG orchestrator, async parallel execution, two-tier memory
                            - - 🔌 [mcp_agent_system](https://github.com/MohammadaminAlbooyeh/mcp_agent_system) — Production-ready MCP agent with 15+ tools (web, database, file, email, code), ReAct loop with self-reflection
                              - - 🔀 [langgraph_workflow_engine](https://github.com/MohammadaminAlbooyeh/langgraph_workflow_engine) — Visual engine for multi-agent workflows: drag-and-drop React builder, 15+ node types, conditional routing, human-in-the-loop approval
                                - - ☁️ [agent-platform-saas](https://github.com/MohammadaminAlbooyeh/agent-platform-saas) — Multi-tenant SaaS platform for LangGraph agents with usage-based billing, per-tenant rate limiting, and MCP tool support
                                  - - 🔭 [agent-observability-service](https://github.com/MohammadaminAlbooyeh/agent-observability-service) — FastAPI service for ingesting and querying traces from AI agents: span trees, latency/cost/error metrics, version comparisons, alerting, LLM-as-judge evaluation, dashboard
                                    -
                                    - **Java / Spring Boot**
                                    - - 📞 [telecom-billing-system](https://github.com/MohammadaminAlbooyeh/telecom-billing-system) — Telecom billing platform (Java 21, Spring Boot 3): Kafka CDR ingestion, pluggable rating engine (call/data/SMS/tiered), Spring Batch monthly invoicing, Flyway-managed PostgreSQL schema
                                      - - 🏷️ [inventory-service](https://github.com/MohammadaminAlbooyeh/inventory-service) — Inventory microservice (Java 17) with Redis stock locks and Kafka saga participation with compensation
                                        - - 🛍️ [cart-service](https://github.com/MohammadaminAlbooyeh/cart-service) — Shopping cart microservice (Java 17), part of the order/inventory/cart saga suite with transactional outbox
                                          - - 🔎 [product-search-engine](https://github.com/MohammadaminAlbooyeh/product-search-engine) — Seller crawlers, Elasticsearch ranking, Kafka price events, price-drop alerts
                                            - - 📚 [digital-library-platform](https://github.com/MohammadaminAlbooyeh/digital-library-platform) — Java 17 + FastAPI: JWT auth, DRM/content encryption, S3 + KMS delivery, Kafka reading events
                                              - - 🏥 [hospital-microservices](https://github.com/MohammadaminAlbooyeh/hospital-microservices) — Hospital information system of 21 microservices across Java/Spring Boot and Python, modeling the patient journey from registration to insurance claim settlement
                                                - - 🏦 [banking-core](https://github.com/MohammadaminAlbooyeh/banking-core) — Multithreaded banking system in pure Java (CLI + REST API): double-entry ledger, idempotency keys, row-locked transfers, PIN + JWT auth with TOTP MFA, Redis-backed caching/sessions
                                                  -
                                                  - **Open-source Python libraries**
                                                  - - 📤 [outboxed](https://github.com/MohammadaminAlbooyeh/outboxed) — Transactional outbox pattern for Python backends: publish an event every time, and only when, a database write commits
                                                    - - ✂️ [chunkwise](https://github.com/MohammadaminAlbooyeh/chunkwise) — Text chunking for RAG with reversible offsets: every chunk is an exact slice of the source document
                                                      -
                                                      - **Python backend & infrastructure**
                                                      - - 🚪 [api_gateway_with_rate_limiting](https://github.com/MohammadaminAlbooyeh/api_gateway_with_rate_limiting) — API gateway with Redis-backed rate limiting and routing
                                                        - - 🔐 [user_authentication_API](https://github.com/MohammadaminAlbooyeh/user_authentication_API) — JWT auth with role-based access control
                                                          - - 🧾 [order_processing_system](https://github.com/MohammadaminAlbooyeh/order_processing_system) — Order processing microservices with JWT auth and async notifications
                                                            - - 💬 [real_time_chat_app](https://github.com/MohammadaminAlbooyeh/real_time_chat_app) — WebSocket chat with Redis Pub/Sub fan-out
                                                              - - 🔔 [real_time_notification_system](https://github.com/MohammadaminAlbooyeh/real_time_notification_system) — Real-time notification infrastructure
                                                                - - ⏱️ [uptime_monitor](https://github.com/MohammadaminAlbooyeh/uptime_monitor) — Production uptime monitoring
                                                                  -
                                                                  - **Data & ETL**
                                                                  - - 🗄️ [Data-Warehouse-for-E-Commerce](https://github.com/MohammadaminAlbooyeh/Data-Warehouse-for-E-Commerce) — End-to-end data warehouse and ETL pipeline
                                                                    - - 🌦️ [weather_ETL_project](https://github.com/MohammadaminAlbooyeh/weather_ETL_project) — Automated weather data ETL
                                                                      -
                                                                      - **Web apps**
                                                                      - - 🌐 [Showcase Website](https://showcase-website-cql3.vercel.app/) — Portfolio site
                                                                        - - 🧮 [Salary Calculator](https://salary-calculator-five-ecru.vercel.app/) — Interactive salary calculator
                                                                          -
                                                                          - </details>

                                                                          ---

                                                                          ## Tech Stack

                                                                          | Area | Tools |
                                                                          |---|---|
                                                                          | **Languages** | Python (advanced), Java 17/21, Kotlin, SQL, Bash, Rust and Go (working knowledge) |
                                                                          | **Frameworks** | FastAPI, Django, Flask, Spring Boot 3, Spring Data JPA |
                                                                          | **AI / Agents** | LangGraph, Model Context Protocol (MCP), multi-agent orchestration |
                                                                          | **Databases & search** | PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, TimescaleDB |
                                                                          | **Async & messaging** | Kafka, Celery, RabbitMQ, Amazon SQS |
                                                                          | **Cloud & DevOps** | AWS, Azure, DigitalOcean, Docker, Kubernetes, Terraform, GitHub Actions, GitLab CI, Linux |
                                                                          | **Architecture** | Microservices, Event-Driven Architecture, Saga / Outbox patterns, Clean Architecture, REST API design |
                                                                          | **Testing & observability** | Pytest, JUnit, integration testing, Prometheus, Grafana, Jaeger |

                                                                          Also shipping a couple of consumer Android apps in Kotlin/Jetpack Compose on the side (BuildCalc, NettoFacile — in closed testing on Google Play).

                                                                          ---

                                                                          ## `GitHub Stats`

                                                                          <p align="center"><samp>CONTRIBUTIONS &nbsp; / &nbsp; STREAKS</samp>samp></p>p>
                                                                          
                                                                          <p align="center">
                                                                            <a href="https://github.com/MohammadaminAlbooyeh#contributions-calendar">
                                                                                  <img src="https://github-readme-streak-stats.herokuapp.com/?user=MohammadaminAlbooyeh&amp;hide_border=false&amp;border=DBEAFE&amp;border_radius=16&amp;card_width=580&amp;locale=en&amp;background=FFFFFF&amp;stroke=CBD5E1&amp;ring=0A66C2&amp;fire=0F766E&amp;currStreakNum=0A66C2&amp;sideNums=0A66C2&amp;currStreakLabel=0A66C2&amp;sideLabels=0F766E&amp;dates=475569" width="580" alt="GitHub contributions, current streak, and longest streak" />
                                                                            </a>a>
                                                                          </p>p>
                                                                       
                                                                          <p align="center">
                                                                              <a href="https://github.com/MohammadaminAlbooyeh#contributions-calendar"><strong>Contribution calendar</strong>strong></a>a>
                                                                              &nbsp;·&nbsp;
                                                                              <a href="https://github.com/MohammadaminAlbooyeh?tab=repositories"><strong>Browse repositories</strong>strong></a>a>
                                                                          </p>p>
                                                                       
                                                                          ---
                                                                       
                                                                          <div align="center">
                                                                       
                                                                            ### Let's build something that stays up.
                                                                       
                                                                          Open to backend roles — remote or based in Italy — where reliability, scale, and clean
                                                                          architecture actually matter.
                                                                       
                                                                          [![Email](https://img.shields.io/badge/Email_Me-amin.albooyeh%40gmail.com-333333?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amin.albooyeh@gmail.com)
                                                                          [![LinkedIn](https://img.shields.io/badge/Connect_on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amin-albooyeh-95a541176/)
                                                                          [![Portfolio](https://img.shields.io/badge/View-Portfolio-333333?style=for-the-badge&logo=vercel&logoColor=white)](https://showcase-website-cql3.vercel.app/)
                                                                       
                                                                          </div>
                                                                       
                                                                          <img src="https://capsule-render.vercel.app/api?type=waving&color=0:233F94,100:0A66C2&height=100&section=footer" />
                                                                          
                                                                            </samp></summary>
                </details>
