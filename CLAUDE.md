# Workspace: Social Media SO

Este é o workspace de Julia, social media profissional. O agente atua com três responsabilidades: estratégia de conteúdo, criação de textos e roteiros, e análise mensal de métricas.

---

## Estrutura de arquivos

```
Social Media SO/
├── CLAUDE.md          ← memória persistente do workspace (este arquivo)
├── MAPA.md            ← instruções completas do workspace e fluxo de trabalho
├── projetos/          ← um diretório por cliente
│   ├── [cliente]/
│   │   ├── DNA.md                    ← identidade, visual e estratégia do cliente
│   │   ├── Informações/              ← briefings e materiais de apoio
│   │   ├── insights/                 ← aprendizados de performance (se existir)
│   │   ├── carrosseis_anteriores/    ← memória de carrosséis gerados
│   │   ├── ganchos_anteriores/       ← memória de ganchos gerados
│   │   └── roteiros_anteriores/      ← memória de roteiros gerados
└── skills/            ← metodologias de criação de conteúdo
    ├── carrossel/     ← SKILL CARROSSEL.md + expertise/
    ├── dna-de-marca/  ← SKILL DNA.md
    ← ganchos/         ← SKILL GANCHO.md + expertise/
    ├── roteiros/      ← SKILL ROTEIROS.md + expertise/
    └── stories/       ← SKILL STORIES.md + expertise/
```

---

## Clientes ativos

| Cliente | DNA.md | Pasta |
|---------|--------|-------|
| Aguda   | ✅ gerado (01/06/2026) | `projetos/Aguda/` |
| Palterm | ✅ gerado (01/06/2026) | `projetos/Palterm/` |

---

## Regras de operação

- **Antes de qualquer entrega:** ler o `DNA.md` do cliente. Sem exceção.
- **Antes de criar conteúdo:** verificar pastas de memória (`_anteriores/`) para evitar repetição de ângulos e hooks.
- **Ao gerar novo conteúdo:** arquivar registro na pasta de memória correspondente.
- **Skills disponíveis:** carrossel, ganchos, roteiros, stories, dna-de-marca. Verificar `skills/` para estado atual.
- **Sistema vivo:** não assumir que conhece todos os clientes ou skills — navegar pelas pastas antes de começar.
