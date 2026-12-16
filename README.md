# agencia-agentes-br

**Skill-orquestradora de agência multi-especialista para o mercado brasileiro.**

Inspirada em estruturas tipo [agency-agents](https://github.com/msitarzewski/agency-agents) e skill-suites de marketing, mas **não** é um dump de 200 personas genéricas. É um sistema de **divisões** com:

- contexto **BR** (LGPD, WhatsApp, CNPJ, GEO/AEO, Pix, cultura comercial)
- **critical evaluation** obrigatória em decisões materiais
- ponte para skills profundas (`organic-visibility-br`, `prospeccao-humanizada-br`, `anti-slop-strict`, `loop-engineering`, …)
- preparo para **agentes de IA** no funil (citabilidade, consistência, handoff humano)

## Install

```bash
git clone https://github.com/vinimrdi/agencia-agentes-br ~/.claude/skills/agencia-agentes-br
```

## Divisões

`estrategia` · `comercial` · `marketing` · `produto` · `design` · `engenharia` · `dados` · `operacoes` · `atendimento` · `compliance`

Cross-cutting: `references/critical-evaluation.md`, `references/contexto-ia-agentes-br.md`.

## Uso

1. Brief mínimo (`assets/modelo-brief.md`)
2. Ativar 1–3 divisões
3. Critical evaluation em planos de risco
4. Síntese 48h / 30d / 90d (`assets/modelo-sintese-executiva.md`)
5. Handoff para skill profunda ou humano

## Fontes de desenho (conceitos)

- agency-agents (roster, template mission/workflow/metrics)
- skill-suites / marketing skills (router + specialists)
- práticas BR 2025–26: GEO, agentic commerce, WhatsApp first-response, governança de IA em agências (ABAP e mercado)
- critical-evaluation / reality-checker (veredito, pre-mortem, evidência)

## Versão

**1.0.0** — Orquestração BR + divisões + critical evaluation + contexto agentes de IA.
