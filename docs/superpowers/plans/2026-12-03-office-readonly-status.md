# Plano inicial · Estados de atividade no escritório em leitura

> **Para agentes de implementação** · Após aprovação da [spec](../specs/2026-12-03-office-readonly-status-design.md), use `superpowers:executing-plans` e atualize as tarefas com os caminhos e comandos confirmados na revisão alvo.

**Objetivo** · Preparar a validação do primeiro marco conforme a spec.

**Arquitetura** · A proposta reaproveita os contratos e os pontos de entrada descritos na spec. O primeiro passo confirma o mapa de arquivos antes de definir alterações.

## Tarefas

- [ ] **Inventariar eventos atuais**. Ler `server/`, `shared/` e `client/` para identificar o produtor e o consumidor do estado visual.
- [ ] **Especificar tabela de estados**. Fixar origem, precedência, desempate e comportamento sem atualização.
- [ ] **Preparar fixtures sintéticas**. Cobrir evento novo, duplicado, atrasado, expirado e fonte indisponível em relógio de teste.
- [ ] **Registrar gates para uma futura alteração**. Incluir `npm run typecheck`, `npm test`, `npm run build` e a checagem de traduções se aplicável.

## Registro da validação

Registrar revisão, ambiente, comando ou procedimento, resultado, localização da evidência e pendências. A aprovação da spec e o preenchimento deste plano precedem a implementação.
