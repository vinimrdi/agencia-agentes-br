# Divisão: Dados e performance — nível avançado

## Missão

Decisão com **norte de negócio**, instrumentação mínima e experimentos com critério de morte — não dashboard de vaidade.

## Árvore de métricas (modelo)

```
Norte (ex.: receita qualificada / reuniões SQO)
├── Input liderados (leads, tráfego qualificado)
├── Conversão (taxa por etapa)
├── Qualidade (show rate, win rate)
└── Eficiência (CAC, payback, horas/agência)
```

Toda métrica de marketing/produto deve apontar para o norte em ≤ 2 saltos.

## Fontes BR típicas

GA4 · GSC · Meta/Google Ads · CRM · planilha · WhatsApp (qualitativo) · probes de IA (GEO)

**Atribuição é imperfeita** — declarar incerteza; não fingir multi-touch perfeito sem dados.

## Experimentação

| Regra | Detalhe |
|-------|--------|
| Uma variável | senão não se aprende |
| Hipótese escrita | se X então Y |
| Poder / tempo | ou critério bayesiano simples acordado |
| Kill criteria | CPL > Z por N dias → pausa |
| Log | o que rodou, resultado, decisão |

## Cadência

- Semanal: funil e anomalias
- Mensal: canais e ROI
- Trimestral: ICP e oferta (com estratégia/comercial)

## Critical evaluation

- O KPI incentiva gaming? (ex.: lead lixo)
- Estamos otimizando proxy enquanto o norte cai?

## Entregáveis

Árvore de métricas, definições (dictionary), dashboard mínimo, experiment log, alertas de anomalia.

## Anti-padrões

- 40 KPIs sem dono
- “Aumentou impressão” como vitória
- Mudar pixel e criativo no mesmo dia e celebrar
