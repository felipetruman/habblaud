# Plano de implementação · Estados de atividade do escritório em leitura

> Executar tarefa por tarefa com `superpowers:executing-plans` após revisão da [spec](../specs/2026-12-03-office-readonly-status-design.md). As caixas registram trabalho futuro.

**Objetivo** · Exibir atividade observada, expirada ou indisponível com indicação de origem e idade.

**Arquitetura e stack** · Node.js/TypeScript com `shared/types.ts`, projeção no fluxo de leitura do escritório e renderização em `client/`.

## Restrições e pontos de revisão

- Não modificar a verdade dos dados enviados ao Habblaud World. Preservar estados e contadores canônicos.
- A falta de eventos não prova pausa. Mostrar pausa só se a origem a declarar expressamente.
- TTL por origem precisa ser revisado com uma amostra ou fixtures; testes usam relógio injetado. Textos de UI passam por `tr()`.

## Marcos para implementação

### 1. Confirmar o contrato temporal

**Arquivos** · `shared/types.ts`, `server/index.ts`, produtor do snapshot do escritório e consumidor em `client/` a localizar.

- [ ] Mapear de onde vêm horário, origem, ID de evento, estado e sinal de indisponibilidade.
- [ ] Definir precedência: último evento válido por agente e origem, desempate estável, atividade observada ou expirada por idade e indisponibilidade explícita.
- [ ] Fixar comportamento com ausência de origem, relógio diferente e duplicata. Preservar `AgentStatus` atual para consumidores existentes.
- [ ] Registrar decisão de TTL por origem e fixtures antes de codar.

### 2. Implementar projeção testável

**Arquivos** · Propostos `shared/activity-observation.ts` e `shared/activity-observation.test.ts`.

- [ ] Escrever testes de evento novo, repetido, atrasado, expirado e origem indisponível.
- [ ] Rodar `npm test -- shared/activity-observation.test.ts` e confirmar comportamento ausente.
- [ ] Implementar projeção pura com `now`, observação anterior e timestamp validados. Acrescentar metadados ao snapshot de leitura pelo produtor existente.
- [ ] Reexecutar os testes, incluindo migração de snapshot sem novos campos.

### 3. Apresentar estado e verificar compatibilidade

**Arquivos** · Componente de status em `client/`, `shared/locales/` e `CHANGELOG.md` conforme guia local.

- [ ] Testar a apresentação de origem, hora e idade, incluindo navegação por teclado e texto acessível.
- [ ] Adicionar textos pt-BR via `tr()` e atualizar catálogo de traduções e changelog se houver mudança visível.
- [ ] Rodar `npm run typecheck`, `npm test`, `npm run build` e `npm run i18n:check`. Verificar fixture local e recuperação quando volta a atualização.
- [ ] Confirmar que a interface não agenda agentes, muda pausa ou interfere em payloads do World.

## Evolução após o marco

| Próxima fase | Pré-condição e entrega |
| --- | --- |
| Auditoria do escritório | Validar operação com os agentes existentes em modo de leitura. |
| Integração com orquestrador | Definir contrato de eventos e escopo de identidade em decisão conjunta com Paperclip. |
| Sistema unificado | Separar decisão de runtime persistente, máquina de estados e superfícies de controle em especificações próprias. |

## Encerramento e reversão

Aceite exige leitura funcional com fixtures, ausência de regressão do snapshot canônico e suíte aprovada. Se houver regressão visual, reverter somente o diff da projeção e da UI.
