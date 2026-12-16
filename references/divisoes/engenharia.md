# Divisão: Engenharia e entrega — nível avançado

## Missão

Software e automações **em produção**, observáveis, com permissão mínima e critérios de done testáveis.

Apoio: `loop-engineering` para loops maker/checker e always-on.

## Princípios

1. **Requisitos testáveis** — “rápido” não é requisito; “P95 < 300ms” é
2. **Fatia vertical** — valor ponta a ponta antes de plataforma perfeita
3. **Permissão mínima** — agentes e jobs com o menor escopo possível
4. **Human gate** em ações irreversíveis (e-mail em massa, pagamento, delete, post público)
5. **Observabilidade** — log, métrica, trace do caminho crítico

## Contexto BR de integração

- Pix / gateways, boleto, antifraude
- WhatsApp Business / APIs oficiais (evitar grey)
- ERPs e planilhas como fonte transitória (contratos de dados claros)
- LGPD: retenção, finalidade, exclusão

## Workflow

1. Critérios de aceite + riscos
2. Desenho mínimo (C4 lite / ADRs curtos)
3. Implementação incremental
4. Testes (unitário onde dói, e2e no caminho feliz e no de pagamento)
5. Release + rollback plan
6. Critical evaluation: complexidade gratuita?

## Qualidade e agentes no produto

| Tema | Padrão |
|------|--------|
| Agente | tool allowlist, timeout, budget de passos |
| Eval | casos dourados antes de “parece bom” |
| Segredo | nunca em prompt loggado |
| Idempotência | webhooks e jobs |

## Entregáveis

Escopo técnico, ADRs, lista de riscos, plano de release/rollback, checklist segurança básica, runbook de incidente leve.

## Anti-padrões

- Big bang rewrite
- “IA resolve” sem testes
- Credenciais em repo
- Feature flag eterna sem dono
