# Roteiro técnico da demonstração

## Cenário

Usar dois pacientes fictícios:

- Paciente A: agendamento ativo a cancelar.
- Paciente B: solicitação elegível na fila.

Não mostrar dados pessoais reais.

## Fluxo

1. Exibir o agendamento ativo de A e a solicitação elegível de B.
2. Cancelar o agendamento de A na Agenda.
3. Demonstrar o evento `consulta.cancelada.v1`.
4. Mostrar a criação da oferta e a publicação de `oferta.criada.v1`.
5. Exibir o aviso simulado para B.
6. Confirmar a oferta de B.
7. Consultar o agendamento e a ocupação na Agenda.
8. Consultar o estado da solicitação na Fila.
9. Consultar métricas em Indicadores.

## Testes de robustez

- Repetir a confirmação com a mesma chave idempotente.
- Tentar confirmar duas vezes simultaneamente.
- Demonstrar uma oferta expirada.
- Demonstrar uma vaga indisponível.
- Mostrar o log correlacionado da tentativa.

## Entregáveis de demonstração

- Vídeo do MVP com até oito minutos.
- Vídeo pitch com até oito minutos.
- Evidências dos testes T01-T08.
- Prints ou capturas dos serviços no Swagger.
- Logs contendo `correlationId`.
