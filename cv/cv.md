# Milan Aleksić

Last updated: 25/12/2026

## Personal

I have been living in Koekelberg (Belgium) with my wife and children since 2011. I hold dual citizenship of Belgium and Serbia.

My website is [aleksic.dev](https://aleksic.dev), email is [milan@aleksic.dev](mailto:milan@aleksic.dev) and X account is [milanaleksic](https://x.com/milanaleksic).
I am fairly active on [github.com/milanaleksic](https://github.com/milanaleksic). My LinkedIn account is [@milanaleksic](https://www.linkedin.com/in/milanaleksic) if you'd like to connect with me.

<details><summary><h2>Education & spoken languages</h2></summary>

Dipl. Ing. Computer Science & Engineering (2008) from the *University of Belgrade* (Serbia), Faculty of Electrical Engineering (ETF). “NARIC – Vlaanderen” [recognized my diploma as M.Sc.](https://aleksic.dev/public/cv-nostrification.pdf)

I speak the following languages: **Serbian** (mother tongue), **English** (fluent), **Dutch** ([C1 Effectiveness 1](https://aleksic.dev/public/cefr_en_overzicht_nt2_aanbod.pdf)), **French** (A2, basic level)

</details>

<details><summary><h2>Keywords</h2></summary>

Java, Spring Boot, Go, Python, AWS, Kubernetes, PostgreSQL, MySQL, ClickHouse, OAuth/SAML/SCIM, agentic AI development (Claude Code, MCP)

</details>

<details><summary><h2>Work experience</h2></summary>

<details><summary><h3>[2026-...] Staff Software Engineer @ Soda (remote; HQ in Brussels, Belgium)</h3></summary>

Member of the platform team, where I lead architectural changes and AI adoption across Product & Engineering to support rapid ARR growth, while staying hands-on. Highlights:

* **Platform core**: migrated the backend from our in-house DI framework to Spring Boot 4, with team-wide conventions enforced by ArchUnit
* **SecureView**: novel pubsub system for real-time data access via an encrypted tunnel between the frontend and a Kubernetes runner on customer premises
* **Usage-based licensing**: built the SPU consumption pipeline end to end (ingest, reconciliation, usage ledger, public API, MCP for business ops) and co-built the internal consumption dashboard
* **Enterprise identity**: SCIM 2.0 provisioning, SAML improvements and service account roles
* **AI & MCP**: end-to-end OAuth solution with dynamic client registration (DCR) for the remote MCP server on our platform
* **Performance & CI/CD**: ClickHouse read paths, MySQL tuning, standardized feature flags, and a faster, sharded backend test pipeline

Increased developer velocity by creating `spritz` (a local E2E development platform), `prosecco` (a desktop client for Soda’s admin APIs) and `chain` (an agentic development system with autonomous PR/CI/CD management and background ticket/review control planes, basically a “factory with the lights on”).
</details>

<details><summary><h3>[2020-2026] Senior Software Engineer @ Soda (remote; HQ in Brussels, Belgium)</h3></summary>

Backend founding engineer of Soda, working on Soda Cloud SaaS. Programming languages I used were Java, Python and Go. I became the company’s go-to backend engineer and MySQL performance expert. Helped scale the company 100x in both customers and revenue since I joined.

Some of the most prominent backend features I worked on were internal frameworks for authorization, feature gates, notification rules, database and search query framework, dependency injection, configuration management, OpenAPI code generator, etc. I also participated in the development of many of Soda’s critical components besides the backend: Decrypter, Guardian, Soda Kubernetes Agent, introduction of ClickHouse etc. I also envisioned and developed an internal devops CLI tool in Go (`dogo`) integrating APIs from AWS, Okta, Datadog, Kubernetes, Soda Cloud Admin API, GitHub.
</details>

<details><summary><h3>[2017-2020] Expert Software Engineer @ TomTom (Ghent, Belgium)</h3></summary>

I worked as an Expert Java Developer in two teams: the MPU Core Coverage Creation & Extension team and later the Hermes team, which took the first steps in integrating OpenStreetMap at TomTom.

- *MLF library*: authored code-generated Java wrapper around GDAL OpenFileGDB (later extended to PostGIS and GeoPackage).
  - Custom ANTLR grammar for extended validation and Python/Markdown doc generator
- *Sinatra*: Led migration of a complex process into AWS for GIS source data digestion
  - PostgreSQL RDS, Spring Boot 2, SQS, ECS, Terraform, Vue.js
- *Pupin*: created machine learning cloud service for data classification (plural junctions problem)
  - Training: PostGIS, Python, Scikit-Learn, XGBoost, (Geo)Pandas, Jupyter and inference on AWS ECS and XGBoost
- *Dumbo*: migration of a heavily used internal batch-processing tool into the cloud
  - AWS Batch, ECS, PostgreSQL, S3, X-Ray; Spring Boot 2, Terraform, Python, Jenkins
- *Nozem*: always-up-to-date OpenStreetMap ingestion service into core TomTom data layer: Kafka, PostgreSQL, Python, Spring Boot, Jenkins
- *Lego*: automated OpenStreetMap features ingestion: k8s, Python, Java, QGIS plugins

</details>

<details><summary><h3>[2013-2017] {Senior, Lead} Software Engineer @ Basware (Aalst, Belgium)</h3></summary>

Projects:

- *Basware Network Portal*: Full-stack development role on online and internal services
  - Tech stack: Play2, Scala, Java8, MongoDB, Spring, Chef, Go
  - Rewrote the core business-rule validation (Java)
- *Basware e-Archiving*: greenfield AWS serverless project based on Java Lambda functions, API GW, DynamoDB, SQS and CloudFormation
- *Norsu* (Groovy, Cucumber, Gradle): Cross-systems end-to-end testing
- Business Metrics dashboards (Akka and Dashing.io)
- Migration of legacy Resin applications to a Tomcat cluster
- *HAL9000* (Go): Flowdock bot (CI/CD automation helper for 100+ developers)

</details>

<details><summary><h3>[2006-2013] Previous work experience</h3></summary>

<p><footer>Reach out for a chat if you'd like more details about anything listed here.</footer></p>

**2014**: Freelance Consultant (remote) @ Gtech UK (*Brussels, Belgium*)

**2011-2013**: Software consultant @ Cronos (Belgium) (*Brussels, Belgium*)

**2009-2011**: Software Engineer II @ Gtech G2 Sports Betting (*Belgrade, Serbia*)

**2007-2009**: Java Developer @ Arius (*Belgrade, Serbia*)

**2006**: Intern software developer @ ESAProjekt (*Katowice, Poland*)

</details>

<details><summary><h2>Selected open source projects</h2></summary>

- **Advent of Code 2023** (Zig): [github.com/milanaleksic/adventofcode2023](https://github.com/milanaleksic/adventofcode2023)
- **Advent of Code 2018** (Go): [github.com/milanaleksic/adventofcode2018](https://github.com/milanaleksic/adventofcode2018)
- **Personal Web site** (Hugo, Cloudflare Pages): [github.com/milanaleksic/aleksic.dev](https://github.com/milanaleksic/aleksic.dev)

</details>

<details><summary><h2>Selected closed source personal projects</h2></summary>

- **Home Laboratory**: Hybrid cluster: ARM/AMD, Proxmox LXCs/metal, home/Oracle Cloud. Uses Ansible for setup and Kubernetes (k3s) for container scheduling of 50+ services. Deep monitoring via Grafana Stack and Prometheus. Migrated away from Nomad in 2025.
- **Thought Train** (Go, PostgreSQL, NATS, htmx) My main side project – a distributed service for feature-rich web page content extraction, note-taking, and book annotation. Uses an ANTLR search query grammar, R2 as object storage, with mobile apps (Flutter for Android/iOS), and a Chrome Extension (Svelte).
- **Novinarnica** (Go): Content crawler and CBR packager for magazines.
- **kube-home-dns** (Go): k8s controller that is at the same time a home DNS server, a NextDNS forwarder, a Cloudflare DNS record syncer and a Caddy config provider for my k8s-free DMZ ingress

</details>
