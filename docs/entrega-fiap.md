# Checklist de entrega FIAP

## Código e infraestrutura

- [ ] Todos os oito repositórios organizados.
- [ ] Contratos REST congelados e versionados.
- [ ] Contratos RabbitMQ congelados e versionados.
- [ ] Banco limpo criado pelo `sfz-infra`.
- [ ] Hibernate cria ou atualiza tabelas em ambiente local.
- [ ] Docker Compose inicia todos os serviços.
- [ ] Health checks operantes.
- [ ] README atualizado em todos os repositórios.
- [ ] Nenhum segredo ou `.env` real versionado.

## Implementação

- [ ] Pacientes implementado.
- [ ] Agenda implementada.
- [ ] Fila implementada.
- [ ] Vagas implementado.
- [ ] Avisos implementado.
- [ ] Indicadores implementado.
- [ ] Cancelamento publica evento.
- [ ] Oferta usa prazo e estados consistentes.
- [ ] Confirmação é idempotente.
- [ ] Concorrência protege a vaga.

## Qualidade

- [ ] Build passa.
- [ ] Testes unitários relevantes passam.
- [ ] Integração com PostgreSQL passa.
- [ ] Integração com RabbitMQ passa.
- [ ] T01 a T08 executados com evidências.
- [ ] Logs usam `correlationId`.
- [ ] Dados pessoais reais não são usados.

## Entrega

- [ ] Swagger disponível para todos os endpoints implementados.
- [ ] Collection Postman ou scripts HTTP documentados.
- [ ] Vídeo pitch concluído, até oito minutos.
- [ ] Vídeo MVP concluído, até oito minutos.
- [ ] Relatório concluído.
- [ ] Link público do Drive verificado.
- [ ] Arquivo `.txt` ou `.doc` preparado para a plataforma FIAP.
- [ ] Arquivo enviado contém o link público dos materiais.

## Conteúdo do relatório

- Resumo executivo.
- Problema do projeto.
- Solução proposta.
- Processo de desenvolvimento.
- Arquitetura e decisões técnicas.
- Evidências dos testes.
- Links dos repositórios e materiais.
- Aprendizados.
- Próximos passos.
