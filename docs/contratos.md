# Contratos REST e mensageria

## Convenções HTTP

- Prefixo: `/api/v1`.
- Sucesso de criação: `201`.
- Sucesso de consulta ou alteração: `200`.
- `400`: requisição inválida.
- `404`: recurso não encontrado.
- `409`: conflito de estado ou disponibilidade.
- `422`: regra de domínio não satisfeita.

Os DTOs devem usar Bean Validation e respostas de erro devem ter:
`codigo`, `mensagem` e `status`.

## Pacientes

| Método | Endpoint | Operação |
|---|---|---|
| `POST` | `/api/v1/pacientes` | Criar |
| `GET` | `/api/v1/pacientes` | Listar |
| `GET` | `/api/v1/pacientes/{id}` | Consultar |
| `PUT` | `/api/v1/pacientes/{id}` | Atualizar |
| `PATCH` | `/api/v1/pacientes/{id}/status` | Ativar ou desativar |

## Agenda

| Método | Endpoint | Operação |
|---|---|---|
| `POST` | `/api/v1/agendamentos` | Criar agendamento |
| `GET` | `/api/v1/agendamentos` | Listar |
| `GET` | `/api/v1/agendamentos/{id}` | Consultar |
| `PATCH` | `/api/v1/agendamentos/{id}/cancelar` | Cancelar |
| `PATCH` | `/api/v1/agendamentos/{id}/confirmar` | Confirmar |
| `GET` | `/api/v1/agendas/disponibilidade` | Consultar disponibilidade |

O endpoint complementar de confirmação deve receber:
`vagaId`, `pacienteId`, `ofertaId` e chave idempotente.

## Fila

| Método | Endpoint | Operação |
|---|---|---|
| `POST` | `/api/v1/fila` | Incluir solicitação |
| `GET` | `/api/v1/fila` | Listar |
| `GET` | `/api/v1/fila/{id}` | Consultar |
| `GET` | `/api/v1/fila/elegiveis` | Consultar elegíveis |
| `PATCH` | `/api/v1/fila/{id}/status` | Alterar estado |

## Vagas

| Método | Endpoint | Operação |
|---|---|---|
| `GET` | `/api/v1/vagas` | Listar vagas |
| `GET` | `/api/v1/ofertas/{id}` | Consultar oferta |
| `POST` | `/api/v1/ofertas/{id}/confirmar` | Confirmar oferta |
| `POST` | `/api/v1/ofertas/{id}/recusar` | Recusar oferta |
| `GET` | `/api/v1/reaproveitamentos` | Listar reaproveitamentos |

Exemplo de confirmação:

```http
POST /api/v1/ofertas/8ec7b6ce-8f55-4b6e-a4bb-79d7e07d2ec9/confirmar
Idempotency-Key: 5c8b28db-5f3f-4f0e-a1ce-e4e24b6c1031
Content-Type: application/json

{
  "vagaId": "6be2e8af-b4ef-43c7-bc20-8a6fd5f4c1b2",
  "pacienteId": "d63d4d31-f40f-4d9b-bb61-f7c252de6d0e"
}
```

Resposta `200`:

```json
{
  "ofertaId": "8ec7b6ce-8f55-4b6e-a4bb-79d7e07d2ec9",
  "status": "CONFIRMADA",
  "agendamentoId": "3a7d8e0f-0bf5-4f9d-ae85-a3b14a91af31"
}
```

Erro `409`:

```json
{
  "codigo": "VAGA_INDISPONIVEL",
  "mensagem": "Vaga nao disponivel",
  "status": 409
}
```

## Avisos e indicadores

| Serviço | Endpoints |
|---|---|
| Avisos | `POST /api/v1/avisos`, `GET /api/v1/avisos/{id}`, `GET /api/v1/avisos/paciente/{id}` |
| Indicadores | `GET /api/v1/indicadores/resumo`, `/cancelamentos`, `/reaproveitamentos`, `/ofertas` |

## RabbitMQ

Exchange: `sfz.eventos`

Todas as mensagens usam a estrutura:

```json
{
  "eventId": "uuid",
  "eventType": "consulta.cancelada.v1",
  "occurredAt": "2027-03-14T10:00:00Z",
  "correlationId": "uuid",
  "payload": {}
}
```

| Evento | Origem | Consumidores |
|---|---|---|
| `consulta.cancelada.v1` | Agenda | Vagas, Indicadores |
| `oferta.criada.v1` | Vagas | Avisos |
| `oferta.confirmada.v1` | Vagas | Fila, Indicadores |
| `oferta.recusada.v1` | Vagas | Indicadores |
| `vaga.reaproveitada.v1` | Vagas | Indicadores |

Routing keys devem usar o mesmo nome versionado do `eventType`.
Exemplos sugeridos:
`sfz.vagas.consulta-cancelada` e
`sfz.indicadores.consulta-cancelada`.
