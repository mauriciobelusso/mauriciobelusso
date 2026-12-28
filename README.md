# Mauricio Belusso

Senior backend engineer in Brazil, working mostly with Java, Kotlin and AWS, and with Angular on the front end. Over 12 years in software, with Java since 2019. Today I'm at Verx, working for Serasa Experian on regulated transactional systems.

[Résumé](https://mauriciobelusso.dev/?lang=en) · [Blog (in Portuguese)](https://blog.mauriciobelusso.dev) · [LinkedIn](https://www.linkedin.com/in/mauriciobelusso) · [Email](mailto:mauriciobelusso@gmail.com)

### Things I've worked on

- **Twelve pods back to two.** An API on EKS kept running out of memory. One screen loaded an entire MongoDB collection on every refresh and filtered it in the JVM. I moved the filter into the query, and reserved memory went from 36 GB to 6 GB. [Write-up](writing/eks-footprint.md)
- **Java 17 to 25 with virtual threads.** CPU went from 100 to 30 mcores and memory from 1.3 GB to 900 MB in the same environment. [Decision record](writing/adr-0001-virtual-threads.md)
- **Batch processing off the API.** Hundreds of thousands of records per run through SQS, with outbox, inbox, retries and a DLQ, while the API stays available. [Post in Portuguese](https://blog.mauriciobelusso.dev/o-lote-nao-passa-pela-api/)
- **Document annotation flow.** Requests go out through Kafka or RabbitMQ, results come back by webhook, and an inbox drops the duplicates. [Post in Portuguese](https://blog.mauriciobelusso.dev/a-integracao-com-kafka/)

### Stack

| | |
| :--- | :--- |
| **Languages** | Java (8 to 25), Kotlin |
| **Backend** | Spring Boot, REST APIs, OAuth2, JWT, JUnit, Mockito |
| **Front end** | Angular, TypeScript, Node.js for tooling |
| **Messaging** | Kafka, RabbitMQ, SQS, SNS |
| **Data** | PostgreSQL, MongoDB |
| **Cloud and delivery** | AWS, Kubernetes (EKS), Helm, Argo Rollouts, Docker, Terraform, Jenkins, GitLab CI |
| **Observability** | Datadog, OpenSearch, CloudWatch |
