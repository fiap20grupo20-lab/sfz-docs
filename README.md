# SUS Fila Zero

Documentação central da implementação do Hackathon FIAP - Fase 5.

## Visão geral

O SUS Fila Zero é um MVP distribuído que demonstra o reaproveitamento seguro de vagas
de consulta após cancelamentos. O ambiente é composto por seis aplicações Spring Boot,
RabbitMQ e PostgreSQL, sem integração com sistemas oficiais ou front-end.

## Documentação

- [Arquitetura e modelo de dados](docs/arquitetura.md)
- [Contratos REST e eventos RabbitMQ](docs/contratos.md)
- [Implantação local](docs/implantacao.md)
- [Plano de testes](docs/testes.md)
- [Roteiro de demonstração](docs/demonstracao.md)
- [Checklist de entrega FIAP](docs/entrega-fiap.md)

## Repositórios da solução

| Repositório | Responsabilidade |
|---|---|
| `sfz-pacientes` | Cadastro e ativação de pacientes |
| `sfz-agenda` | Vagas, agendamentos e confirmação de ocupação |
| `sfz-fila` | Solicitações de espera e elegibilidade |
| `sfz-vagas` | Reservas, ofertas e expiração |
| `sfz-avisos` | Notificações simuladas |
| `sfz-indicadores` | Métricas e projeções |
| `sfz-infra` | Compose, banco, RabbitMQ e fixtures |
| `sfz-docs` | Contratos, arquitetura e evidências |

## Fluxo principal

1. A Agenda cancela um agendamento e publica `consulta.cancelada.v1`.
2. O serviço de Vagas recebe o evento, valida a vaga e consulta candidatos elegíveis.
3. Uma oferta é criada com prazo limitado e gera `oferta.criada.v1`.
4. O serviço de Avisos simula a notificação do paciente.
5. O paciente confirma a oferta por API.
6. O serviço de Vagas consulta a Agenda e confirma a ocupação com chave idempotente.
7. Após a confirmação efetiva, a oferta é confirmada e os eventos são publicados.

## Limites do MVP

- Dados exclusivamente fictícios.
- Comunicação entre serviços HTTP ou RabbitMQ.
- Sem front-end ou canais reais de comunicação.
- Sem integração com sistemas oficiais do SUS.
- Sem o uso de dados clínicos reais.
