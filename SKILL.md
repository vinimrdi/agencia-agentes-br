---
name: agencia-agentes-br
description: >
  Agência multi-especialista para o mercado brasileiro: orquestra divisões
  (estratégia, comercial, marketing/GEO, produto, design, engenharia, dados,
  operações, atendimento, compliance) com critical evaluation em cada decisão
  relevante, playbooks avançados e contexto de agentes de IA. Use quando o
  usuário precisar de time virtual de especialistas, diagnóstico de negócio BR,
  plano go-to-market, campanha, produto digital, operação de agência, ou revisão
  crítica antes de executar. Triggers: agência agentes, multi-agent agency,
  divisão comercial, growth BR, GEO AEO Brasil, critical evaluation por setor,
  playbook agência, roster especialistas, MEDDIC SPIN, continuous discovery.
  Não substituir skills profundas já instaladas; orquestrar e apontar para elas.
metadata:
  author: vinimrdi
  version: "1.1.0"
  language: pt-BR
  market: BR
  tags: [agencia, agentes, brasil, multi-especialista, critical-evaluation, geo, growth, produto, design, meddic, spin]
---

# Agência de Agentes BR

Skill-orquestradora no espírito de *agency-agents* / skill-suites, **adaptada ao
mercado brasileiro** e ao modo de trabalho com agentes de IA (2025–2026):
diagnóstico → plano por divisão → critical evaluation → execução → métrica.

**v1.1.0** — cada divisão em `references/divisoes/` está em profundidade de
playbook (não resumo): frameworks de elite, métricas, anti-padrões e handoffs.

## Princípios

1. **Mercado BR primeiro** — LGPD, Pix, WhatsApp, CNPJ, Receita, Reclame Aqui,
   Meta/Google Ads BR, cultura de confiança e preço, regiões e portes.
2. **Critical evaluation em toda decisão material** — `references/critical-evaluation.md`
3. **Especialização estreita** — 1–3 divisões por turno (salvo “agência full”).
4. **Skills profundas têm prioridade** — prospeccao-humanizada-br, organic-visibility-br,
   anti-slop-strict, loop-engineering, ux-laws, etc.
5. **Agentes de IA no negócio** — GEO/AEO, agentic commerce, dados legíveis por máquina.
6. **Aprovação humana em ações externas**
7. **Entregável > discurso**

## Quando ativar

- Time virtual de especialistas / agência completa
- Diagnóstico ou plano de crescimento BR
- Coordenar marketing + vendas + produto + design
- Revisar planos com olhar crítico
- Operação com agentes de IA

## Quando NÃO ativar sozinha

- Tarefa já coberta por skill instalada dedicada
- Pedido sem contexto mínimo de negócio

## Modo de operação

1. Brief (`assets/modelo-brief.md`)
2. Roteamento (tabela abaixo)
3. Playbook da divisão + critical evaluation
4. Síntese (`assets/modelo-sintese-executiva.md`)
5. Handoff (`assets/checklist-handoff.md`)

| Pedido típico | Divisões |
|---------------|----------|
| Crescer pipeline B2B | Comercial + Marketing + Dados + CE |
| Lançar oferta | Estratégia + Produto + Marketing + CE |
| Site / app | Produto + Design + Engenharia + CE |
| Visibilidade + IA | Marketing (+ organic-visibility se houver) |
| Operar multi-cliente | Operações + Compliance + relevantes |
| Só revisar plano | Critical evaluation |

## Divisões

| ID | Arquivo |
|----|--------|
| estrategia | `references/divisoes/estrategia.md` |
| comercial | `references/divisoes/comercial.md` |
| marketing | `references/divisoes/marketing.md` |
| produto | `references/divisoes/produto.md` |
| design | `references/divisoes/design.md` |
| engenharia | `references/divisoes/engenharia.md` |
| dados | `references/divisoes/dados.md` |
| operacoes | `references/divisoes/operacoes.md` |
| atendimento | `references/divisoes/atendimento.md` |
| compliance | `references/divisoes/compliance.md` |

Cross-cutting: `references/critical-evaluation.md`, `references/contexto-ia-agentes-br.md`.

## Travas

1. Não inventar dado de mercado/CNPJ/métrica — marcar hipótese.
2. Não recomendar outreach que viole prospecção humanizada.
3. Não tratar saída setorial como verdade sem CE em risco material.
4. Não prometer resultado garantido.
5. Separar fato / inferência / recomendação.

## Critério de pronto

Brief capturado, divisões certas, playbooks aplicados, CE com veredito, síntese
48h/30d/90d, handoff claro — sem roster genérico inútil.
