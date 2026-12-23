# banking-service

> **Aviso:** este código **não é de minha autoria**. Ele faz parte de um curso da Alura sobre observabilidade e métricas (Back-ends Modernos em Java: Reatividade, Observabilidade e Performance, instrutor: João Victor). Mantenho aqui apenas para estudo e consulta.

## O que faz

API REST reativa para cadastro de agências. Antes de salvar, consulta o [banking-validation](https://github.com/pedrobuzolin/banking-validation-observabilidade) e só cadastra agências com situação `ATIVO`.

## Tecnologias

Java 21, Quarkus 3.15.1, Mutiny, Hibernate Reactive com Panache, PostgreSQL, Redis, Kafka com Avro, Micrometer, Prometheus, OpenTelemetry e Jaeger.

## Onde consultar cada assunto

| Assunto | Arquivo (dentro de `src/main/java/com/alura/agencias`, quando for Java) |
|---|---|
| Endpoints reativos | `controller/AgenciaController.java` |
| Encadeamento com Mutiny, métricas e spans | `service/AgenciaService.java` |
| Cache com Redis (TTL de 1 hora) | `service/cache/RedisCacheService.java` |
| REST Client | `service/http/SituacaoCadastralHttpService.java` |
| Consumidor Kafka | `service/messaging/RemoverAgenciaService.java` |
| Coleta de métricas | `prometheus.yml` |
| Envio de traces | `otel-collector-config.yaml` |
| Imagem nativa | `src/main/docker/Dockerfile.native-micro` e `application.properties` |

## Endpoints

| Método | Caminho |
|---|---|
| POST, PUT | `/agencias` |
| GET, DELETE | `/agencias/{id}` |
| GET | `/metrics` |

## Como rodar

Precisa de JDK 21 e Docker.

1. No projeto `banking-validation`, suba a infraestrutura (Kafka, Schema Registry, Redis) e a aplicação:
   ```bash
   docker compose up -d
   ./mvnw quarkus:dev
   ```
2. Neste projeto, suba só os serviços de apoio. O `docker compose up` completo também subiria uma imagem pronta de terceiros (`joao0212/banking-service:v1`), e não este código.
   ```bash
   docker compose up -d postgres-db-alura-banking-service prometheus otel-collector jaeger
   ./mvnw quarkus:dev
   ```

Prometheus: http://localhost:9090. Jaeger: http://localhost:16686.
