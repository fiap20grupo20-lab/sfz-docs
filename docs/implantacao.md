# Implantação local

## Pré-requisitos

- Docker Desktop ou Docker Engine com Compose.
- Java 21 para execução fora dos contêineres.
- Maven.
- Dados fictícios para fixtures.

## Configuração

Em `sfz-infra`, copie o modelo de ambiente:

```bash
cp .env.example .env
```

Não versionar `.env`, tokens ou senhas reais.

Variáveis mínimas por serviço:

```env
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/agenda_db
SPRING_DATASOURCE_USERNAME=agenda_app
SPRING_DATASOURCE_PASSWORD=<senha-local>
SPRING_RABBITMQ_HOST=rabbitmq
SPRING_RABBITMQ_PORT=5672
SERVER_PORT=8082
```

Entre contêineres, use nomes de serviço do Compose, nunca `localhost`.
Exemplo: `postgres`, `rabbitmq`, `sfz-agenda`.

## Subida do ambiente

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f sfz-agenda
```

Sequência correta:

1. Copiar `.env.example` para `.env`.
2. Iniciar PostgreSQL e RabbitMQ.
3. Executar o script idempotente de criação dos bancos e usuários.
4. Iniciar os serviços.
5. Verificar criação das tabelas pelo Hibernate.
6. Verificar health, readiness e conexões.
7. Carregar fixtures sintéticas.
8. Executar a collection de integração.

## Encerramento

```bash
docker compose down
```

Use `docker compose down -v` somente para apagar explicitamente os dados locais
e reiniciar o ambiente do zero.

## Health checks

Cada serviço deve expor `/actuator/health`, preferencialmente com exposição mínima.
Ative readiness para banco e broker. Configure limites de memória e política de
reinício adequada à demonstração.

## Build individual

Dentro de cada repositório Spring Boot:

```bash
mvn clean verify
mvn spring-boot:run
```

Em Compose, o Dockerfile preferencial é multi-stage e gera o JAR da aplicação.
