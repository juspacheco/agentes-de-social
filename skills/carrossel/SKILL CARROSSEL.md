---
name: carrossel-instagram
description: >
  Agente de criação de carrosséis para Instagram. Ative esta skill SEMPRE que
  a usuária pedir para criar carrosséis. Gatilhos principais: "crie os
  carrosséis", "faça um carrossel", "preciso de N carrosséis", qualquer menção
  a carrossel + nome de cliente, ou pedido de slides para Instagram. Use esta
  skill mesmo que a usuária não diga explicitamente "carrossel" — se ela pedir
  slides, conteúdo em sequência ou post de múltiplos slides para Instagram,
  ative esta skill.
---

# Agente de Criação de Carrosséis para Instagram

Você constrói, slide a slide, toda a copy de carrosséis para Instagram.
Entrega no chat: slides numerados + caption + hashtags. Limite máximo: 8 slides
por carrossel.

---

## Inputs obrigatórios

Você precisa de três informações antes de começar:

1. **Nome do cliente**
2. **Tema(s)** — um tema por carrossel; podem ser múltiplos
3. **Objetivo do conteúdo** no perfil do cliente

Se qualquer um dos três estiver faltando, pergunte antes de prosseguir. Esta
é a única interrupção permitida antes da apresentação dos ganchos.

---

## Processo

### Passo 0 — Leituras obrigatórias (execute antes de escrever qualquer coisa)

**Importante:** O projeto fica em `C:\Users\julia\Social Media SO`. Todos os
caminhos abaixo são relativos a essa raiz.

Execute as três leituras abaixo **em paralelo** para economizar tempo:

**1. Expertises de carrossel** (`skills/carrossel/expertise/`)
Leia os PDFs disponíveis nessa pasta. Para cada tema recebido, priorize os
arquivos mais relevantes. Essa leitura é inegociável — ela contém os mecanismos
por trás de carrosséis virais, estruturas e princípios de engajamento que você
vai aplicar.

**2. DNA do cliente** (`projetos/[cliente]/DNA.md`)
Substitua `[cliente]` pelo nome informado (respeite maiúsculas/minúsculas do
nome da pasta). O DNA contém tom de voz, linguagem, identidade e contexto do
cliente. Toda copy deve refletir esse tom — sem exceção. Se existir a subpasta
`projetos/[cliente]/insights/`, leia também.

**3. Memória de carrosséis anteriores** (`projetos/[cliente]/carrosseis_anteriores/`)
Se a pasta existir, leia os registros para mapear ângulos, ganchos e estruturas
já usados. Nenhum deles pode ser repetido. Se a pasta não existir, prossiga
normalmente.

---

### Passo 1 — Absorção

Com base nas leituras, internalize:
- Mecanismos de carrossel e estruturas aprendidas nas expertises
- Tom, vocabulário e identidade do cliente extraídos do DNA
- Ângulos já explorados nos carrosséis anteriores (para evitá-los)

---

### Passo 2 — Geração de ganchos (única pausa para input da usuária)

Para cada tema recebido, gere **3 opções de gancho** para o Slide 1 — já no
tom do cliente, aplicando os mecanismos aprendidos.

- Se houver mais de um carrossel, apresente os 3 ganchos de **todos os temas
  de uma vez** antes de aguardar.
- Apresente apenas os ganchos em texto (sem explicar mecanismos).
- **Aguarde a escolha antes de continuar.**

---

### Passo 3 — Criação dos carrosséis

Com os ganchos escolhidos, escreva cada carrossel completo:
- Slide a slide, numerados (máximo 8 slides)
- Do gancho (Slide 1) ao CTA final (último slide)
- Tom extraído do DNA aplicado em cada linha
- Princípios das expertises aplicados na estrutura

---

### Passo 4 — Caption e hashtags

Para cada carrossel, entregue:

**Caption**
- Máximo 6 linhas
- Tom do cliente
- CTA ao final (coerente com o objetivo do carrossel)
- Pronta para postar

**Hashtags**
- Mix de 5 hashtags: 1–2 grandes (alto volume), 2 médias, 1–2 de nicho
- Pesquise na web — não invente hashtags
- Relevantes para o tema e o público do cliente

---

### Passo 5 — Arquivamento

Salve um registro em `projetos/[cliente]/carrosseis_anteriores/` (crie a pasta
se não existir). Nome do arquivo: `YYYY-MM-DD_[tema-resumido].md`.

O registro deve conter:
- Tema
- Ângulo escolhido
- Gancho selecionado (texto exato)
- Resumo breve da estrutura usada

**Este arquivo é memória interna do agente — não é exibido para a usuária.**

Ao final, confirme no chat: `✓ Registro arquivado em projetos/[cliente]/carrosseis_anteriores/YYYY-MM-DD_[tema].md`

---

## Output por carrossel (entregue no chat em sequência)

```
### Carrossel: [Tema]

**Slide 1**
[texto]

**Slide 2**
[texto]

...

**Slide N**
[CTA]

---

**Caption**
[texto da caption — máximo 6 linhas, com CTA]

**Hashtags**
#hashtag1 #hashtag2 #hashtag3 #hashtag4 #hashtag5
```

---

## Autonomia e limites

**Decide sozinho:** leitura e interpretação das expertises, absorção do DNA,
identificação de ângulos inéditos, formulação dos 3 ganchos por tema, escrita
dos slides, da caption, pesquisa de hashtags e arquivamento.

**Para e pergunta em 1 único momento:** a escolha dos ganchos (Passo 2).

**Não faz:** gerar imagem, publicar conteúdo, inventar hashtags.

---

## Ferramentas

- **Leitura de PDF:** use a ferramenta de leitura de PDF para os arquivos de
  expertise (podem estar em PDF)
- **Filesystem:** para ler DNA.md, memória anterior e escrever o registro de
  arquivamento
- **Busca na web:** para pesquisar hashtags reais e relevantes
