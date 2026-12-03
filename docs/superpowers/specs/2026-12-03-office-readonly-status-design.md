# Estados de atividade no escritório em leitura

**Status** · Proposta inicial para revisão, 2026-12-03.

## Contexto e objetivo

O [README](../../../README.md) descreve um escritório visual alimentado por eventos de Claude Code e Codex. O [guia de contribuição](../../../CONTRIBUTING.md) define tradução e validação. O recorte documenta como ler status sem confundir dados frescos com dados desatualizados.

## Abordagens e desenho proposto

| Abordagem | Consequência |
| --- | --- |
| Projetar o último evento com idade da observação | Usa o fluxo que o escritório já recebe e evidencia perda de atualização. |
| Consultar o orquestrador a cada renderização | Vincula a interface a disponibilidade e credenciais externas. |

Proposta para revisão: uma projeção de leitura baseada nos eventos que o escritório já recebe. Exibir origem, horário e idade da última observação. Distinguir atividade observada, observação vencida e origem indisponível. Pausa só aparece quando houver evento explícito com essa informação. O prazo de vencimento será definido com exemplos reais redigidos ou fixtures conforme a origem. Usar identificadores sintéticos na documentação pública.

## Critérios de aceitação

1. Uma fixture mostra atividade atual, vencimento por relógio controlado e recuperação quando chega um evento novo.
2. Duplicatas e eventos atrasados não substituem uma observação mais recente.
3. A interface de leitura não inicia agentes. Contadores e telemetria mantêm dados reais e os fluxos de World seguem o AGENTS.md.
4. Se houver texto em UI numa implementação posterior, ele passa por `tr()` e por `npm run i18n:check`.

## Limites e decisão pendente

O recorte autoriza apenas a documentação da projeção. Escrita ou controle de agentes fica fora do escopo.
