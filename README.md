# Mauricio Belusso

Senior software engineer in Brazil, working mostly with Java and AWS on the backend and Angular on the front end. Over 12 years in software, with Java since 2019. Today I'm at Verx, working for Serasa Experian on regulated transactional systems, where I also review PRs, mentor other developers and help drive architecture decisions.

[Résumé](https://mauriciobelusso.dev/?lang=en) · [Full career history](https://mauriciobelusso.dev/career.en.md) · [Blog (in Portuguese)](https://blog.mauriciobelusso.dev) · [LinkedIn](https://www.linkedin.com/in/mauriciobelusso) · [Email](mailto:mauriciobelusso@gmail.com)

### Recent work

- **Twelve pods back to two.** An API on EKS kept running out of memory. One screen loaded an entire MongoDB collection on every refresh and filtered it in the JVM. I moved the filter into the query, and reserved memory went from 36 GB to 6 GB. [Write-up](writing/eks-footprint.md)
- **Java 17 to 25 with virtual threads.** CPU went from 100 to 30 mcores and memory from 1.3 GB to 900 MB in the same environment. [Decision record](writing/adr-0001-virtual-threads.md)
- **Batch processing off the API.** Hundreds of thousands of records per run through SQS, with outbox, inbox, retries and a DLQ, while the API stays available. [Post in Portuguese](https://blog.mauriciobelusso.dev/o-lote-nao-passa-pela-api/)
- **Document annotation flow.** Requests go out through Kafka or RabbitMQ, results come back by webhook, and an inbox drops the duplicates. [Post in Portuguese](https://blog.mauriciobelusso.dev/a-integracao-com-kafka/)
- **Layouts without a deploy.** A rendering engine for notification documents. The operations team publishes new layouts on its own, with no code change. [Post in Portuguese](https://blog.mauriciobelusso.dev/o-layout-saiu-do-deploy/)
- **Live notifications and file uploads.** WebSockets authenticated by token, with SNS and SQS, so each notification reaches only its user. S3 uploads through signed URLs.

### Before that

- **Softfocus.** Kotlin. Built the integration that sends Santander's credit proposals to BACEN, Brazil's central bank, and refactored a Struts monolith step by step.
- **INCRA, through Mirante.** Lead developer in a team of 5, starting on both backend and Angular. Digital signatures with ICP-Brasil, gov.br login, and a GitLab pipeline in place of manual deploys.
- **Porto Seguro's SuperApp, through OSF Digital.** Changed the logging library of an app with about 3 million users and rolled it out to about 70 microservices. Cut the company pipeline's deploy from 15-20 to 8-10 minutes. Observability with Terraform.
- **VIASOFT.** Product lead of the sales platform, with 4 developers and 1 QA. Java and Spring Boot backend, Angular portal, integration with a Delphi ERP.

I started out in Delphi in 2014, so legacy systems are familiar ground.

### Stack

| | |
| :--- | :--- |
| **Languages** | Java (8 to 25), Kotlin, TypeScript |
| **Backend** | Spring Boot, microservices, REST APIs, WebSockets, virtual threads, OAuth2, JWT |
| **Front end** | Angular, RxJS, Node.js for tooling |
| **Messaging** | Kafka, RabbitMQ, SQS, SNS |
| **Data** | PostgreSQL, MongoDB, Mongock |
| **Tests** | JUnit, Mockito |
| **Cloud and delivery** | AWS (EKS, S3, SQS, SNS, CloudWatch), Kubernetes, Helm, Argo Rollouts, Docker, Terraform, Jenkins, GitLab CI |
| **Observability** | Datadog, OpenSearch, CloudWatch |
