# Arquitetura

## Topologia

Cada serviço Spring Boot possui uma porta, banco lógico e responsabilidades independentes.
Não há compartilhamento de entidades JPA ou referências estrangeiras entre bancos.

| Serviço | Porta | Banco lógico | Responsabilidade |
|---|---:|---|---|
| `sfz-pacientes` | 8081 | `pacientes_db` | Pacientes |
| `sfz-agenda` | 8082 | `agenda_db` | Vagas e agendamentos |
| `sfz-fila` | 8083 | `fila_db` | Solicitações de espera |
| `sfz-vagas` | 8084 | `vagas_db` | Ofertas e reaproveitamento |
| `sfz-avisos` | 8085 | `avisos_db` | Notificações simuladas |
| `sfz-indicadores` | 8086 | `indicadores_db` | Métricas |

## Comunicação

- REST síncrono para confirmações e validações no fluxo de aceitação.
- RabbitMQ assíncrono para fatos de domínio.
- Exchange `sfz.eventos`, do tipo `topic`, persistente.
- Filas independentes por consumidor.
- ACK após persistência da alteração local.
- Dedupe por `eventId`.
- Retry limitado, DLQ e logs com `correlationId`.

## Modelo mínimo

### Pacientes

- `pacientes`: `id`, `nome`, `email`, `telefone`, `ativo`, `created_at`
- Índice único para o identificador de cadastro adotado pelo projeto.

### Agenda

- `vagas`: `id`, `unidade_id`, `especialidade`, `inicio_em`, `status`, `versao`
- `agendamentos`: `id`, `vaga_id`, `paciente_id`, `status`, `created_at`
- Estados da vaga: `DISPONIVEL`, `RESERVADA`, `OCUPADA`.
- Estados do agendamento devem incluir histórico, por exemplo `ATIVO`, `CANCELADO`
  e `CONFIRMADO`.

### Fila

- `solicitacoes_espera`: `id`, `paciente_id`, `unidade_id`, `especialidade`,
  `prioridade_regulatoria`, `encaminhamento_valido`, `status`, `entrada_em`
- Índice único parcial para impedir solicitações equivalentes simultaneamente ativas.
- Estados: `AGUARDANDO`, `ATENDIDA`.

### Vagas

- `ofertas`: `id`, `vaga_id`, `paciente_id`, `solicitacao_id`, `status`,
  `expira_em`, `created_at`
- `reaproveitamentos`: `id`, `vaga_id`, `oferta_id`, `confirmado_em`
- `eventos_processados`: `event_id`, `event_type`, `processed_at`
- Estados da oferta: `PENDENTE`, `CONFIRMADA`, `RECUSADA`, `EXPIRADA`.

### Avisos

- `notificacoes`: `id`, `oferta_id`, `paciente_id`, `canal`, `status`,
  `tentativas`, `created_at`

### Indicadores

- `eventos_processados`: `event_id`, `event_type`, `occurred_at`
- Tabelas ou consultas agregadas para cancelamentos, ofertas e reaproveitamentos.

## Persistência

Os bancos e usuários são criados pelo script idempotente de `sfz-infra`.
Hibernate cria e atualiza tabelas locais com
`spring.jpa.hibernate.ddl-auto=update` apenas em desenvolvimento.
Não são permitidas foreign keys entre bancos.

IDs devem ser UUID. Timestamps devem usar `Instant` ou `OffsetDateTime` em UTC,
expostos em JSON no formato ISO 8601. Endpoints usam o prefixo `/api/v1`.

## Coordenação da confirmação

Na confirmação de uma oferta, `sfz-vagas` deve:

1. Validar status `PENDENTE` e prazo ainda vigente.
2. Reservar a vaga na Agenda por chamada REST com chave idempotente.
3. Confirmar somente a oferta local após confirmação efetiva da Agenda.
4. Publicar `oferta.confirmada.v1`.

Na Agenda, a confirmação deve ser realizada em transação usando controle otimista
por versão ou atualização condicional. Duas confirmações concorrentes devem produzir
um único sucesso.
