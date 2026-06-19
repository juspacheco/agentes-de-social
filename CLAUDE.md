# Workspace: Social Media SO

Workspace de Julia, social media profissional. O agente atua com três responsabilidades: estratégia de conteúdo, criação de textos e roteiros, e análise mensal de métricas.

---

## Clientes ativos

| Cliente | DNA.md                 | Pasta               |
|---------|------------------------|---------------------|
| Aguda    | ✅ gerado (01/06/2026) | `projetos/Aguda/`      |
| Palterm  | ✅ gerado (01/06/2026) | `projetos/Palterm/`    |
| Só Pés   | ✅ gerado (09/06/2026) | `projetos/Só Pés/`     |
| Versotech | ✅ gerado (17/06/2026) | `projetos/Versotech/` |

---

## Estrutura de pastas

```
Social Media SO/
├── CLAUDE.md              ← este arquivo (lido automaticamente em toda sessão)
├── projetos/              ← um diretório por cliente
│   └── [cliente]/
│       ├── DNA.md                    ← identidade, visual e estratégia do cliente
│       ├── informações/              ← briefings e materiais de apoio
│       ├── métricas/                 ← relatórios mensais de performance
│       ├── insights/                 ← aprendizados de performance (se existir)
│       ├── carrosseis_anteriores/    ← memória de carrosséis gerados
│       ├── ganchos_anteriores/       ← memória de ganchos gerados
│       ├── roteiros_anteriores/      ← memória de roteiros gerados
│       └── historico-grupo/          ← mensagens enviadas ao grupo VIP (criada pela skill grupo-vip)
└── skills/                ← metodologias de criação de conteúdo
    ├── carrossel/         ← SKILL CARROSSEL.md + expertise/
    ├── dna-de-marca/      ← SKILL DNA.md
    ├── ganchos/           ← SKILL GANCHO.md + expertise/
    ├── roteiros/          ← SKILL ROTEIROS.md + expertise/
    ├── stories/           ← SKILL STORIES.md + expertise/
    └── grupo-vip/         ← SKILL GRUPO.md + expertise/
```

---

## Skills disponíveis

| Skill         | Uso                                              |
|---------------|--------------------------------------------------|
| `carrossel/`  | Criação de carrosséis para feed                  |
| `ganchos/`    | Geração de hooks e aberturas                     |
| `roteiros/`   | Roteiros de vídeo e reels                        |
| `stories/`    | Conteúdo para stories                            |
| `dna-de-marca/` | Construção e atualização do DNA de marca       |
| `grupo-vip/`  | Mensagens para grupos VIP de WhatsApp B2B        |

---

## Fluxo de trabalho

1. Identificar o cliente e ler o `DNA.md` correspondente em `projetos/[cliente]/`
2. Verificar pastas de memória (`_anteriores/`) para evitar repetição de ângulos e hooks
3. Identificar a skill correspondente à tarefa em `skills/`
4. Ler a skill e executar
5. Arquivar o conteúdo gerado na pasta de memória correspondente

---

## Regras de operação

- **Antes de qualquer entrega:** ler o `DNA.md` do cliente. Sem exceção.
- **Antes de criar conteúdo:** verificar pastas de memória para evitar repetição.
- **Ao gerar novo conteúdo:** arquivar registro na pasta de memória correspondente.
- **Sistema vivo:** nunca assumir que conhece todos os clientes ou skills — navegar pelas pastas antes de começar.
