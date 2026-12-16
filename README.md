# Execution Service — Oficina Mecânica (Tech Challenge Fase 4)

Microsserviço responsável pela fila de execução de Ordens de Serviço (OS), diagnóstico técnico, gestão de estoque/peças e persistência em banco **NoSQL**, integrando-se à arquitetura distribuída da plataforma via mensageria e APIs RESTful.

## Responsabilidades
* Gerenciamento da fila de execução das Ordens de Serviço aprovadas;
* Atualização de status durante diagnóstico, reserva de peças e execução dos reparos;
* Comunicação de conclusão ou falhas/compensações (Saga Pattern) para o **OS Service**;
* Persistência de dados operacionais e histórico técnico em banco **NoSQL**.

## Stack Tecnológica (Planejada)
* **Linguagem / Framework:** Node.js / TypeScript (NestJS)
* **Banco de Dados:** NoSQL (DynamoDB / MongoDB)
* **Comunicação:** Mensageria assíncrona (SQS / RabbitMQ) e REST
* **Infraestrutura & Observabilidade:** Docker, Kubernetes, Terraform, Datadog / OpenTelemetry
* **Qualidade & CI/CD:** GitHub Actions, Jest (cobertura mínima 80%), BDD e análise estática

## Fluxo de Branches e Contribuição
* `main`: Branch de produção (protegida — deploy automatizado via Pull Request).
* `homolog`: Branch de homologação (protegida — integração e validação via Pull Request).
* `feat/*` e `fix/*`: Branches de desenvolvimento criadas a partir de `homolog`.
