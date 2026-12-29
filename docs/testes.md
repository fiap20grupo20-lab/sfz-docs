# Plano de testes

## Cenários obrigatórios

| ID | Cenário | Resultado esperado |
|---|---|---|
| T01 | Cancelamento até aceite | Agenda ocupada uma vez, fila atendida e indicador atualizado |
| T02 | Dois aceites simultâneos | Apenas um sucesso; concorrente recebe `409` |
| T03 | Repetição de `eventId` e confirmação | Sem duplicação de oferta ou agendamento |
| T04 | Oferta expirada | `409` ou `422`; nenhuma ocupação |
| T05 | Oferta recusada | Estado `RECUSADA`; vaga volta ao processo |
| T06 | Agenda indisponível no aceite | Sem confirmação falsa; repetição recuperável |
| T07 | Mensagem inválida ou falha persistente | DLQ e rastreabilidade |
| T08 | Subida do Compose do zero | Tabelas criadas e health checks saudáveis |

## Pirâmide de testes

### Unitários

Cobrir máquinas de estados, expiração, elegibilidade e idempotência:

- `Vaga`: `DISPONIVEL` -> `RESERVADA` -> `OCUPADA`
- `Oferta`: `PENDENTE` -> `CONFIRMADA`, `RECUSADA` ou `EXPIRADA`
- `Solicitacao`: `AGUARDANDO` -> `ATENDIDA`

Usar JUnit 5 e Mockito. Não usar dados reais de pacientes.

### Integração

Executar PostgreSQL e RabbitMQ em contêineres. Validar:

- Criação e atualização de entidades JPA.
- Concorrência na confirmação da vaga.
- Dedupe por `eventId`.
- Persistência local antes do ACK.
- Fluxo de retry e DLQ.

### Ponta a ponta

Executar a collection via Postman/Newman ou scripts HTTP. Registrar:

- Comandos utilizados.
- Requisições e respostas.
- Estado dos bancos.
- Logs com `correlationId`.
- Capturas de tela ou vídeo.

## Evidências

Armazenar evidências em `sfz-docs/evidencias/`, separadas por T01-T08.
Não incluir dados pessoais ou segredos.
