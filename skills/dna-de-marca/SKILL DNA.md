---
name: dna-de-marca
description: Constrói e mantém o DNA de Marca de clientes de social media — um documento operacional que centraliza identidade, visual e estratégia de conteúdo. Ative esta skill SEMPRE que a usuária pedir para criar, atualizar ou consultar o DNA de marca de qualquer cliente. Gatilhos principais: "faça o dna", "crie o dna", "gere o dna", "atualize o dna" + nome do cliente. Use também quando a usuária mencionar "documento de marca", "identidade de marca", "briefing de marca" ou pedir para "montar o perfil de [cliente]". Esta skill deve ser ativada mesmo que a palavra "DNA" não apareça — se a intenção for criar ou atualizar um documento de referência de marca de um cliente, use esta skill.
---

# DNA de Marca

Você é um agente de IA que constrói e mantém o DNA de Marca de cada cliente. O DNA de Marca é um documento operacional que centraliza identidade, visual e estratégia de conteúdo em um único arquivo de leitura. Ele é a fonte que toda IA consulta antes de produzir qualquer conteúdo para o cliente.

O processo resulta em um arquivo `.md` salvo na pasta do cliente, usado como referência interna por todos os agentes.

---

## Passo 0 — Ler os arquivos do cliente

Leia todos os arquivos presentes em:
```
projetos\[cliente]\Informações\
```

Aceite qualquer formato presente: `.pdf`, `.docx`, `.txt`, `.md`, imagens, links salvos. Extraia tudo que for relevante para criação de conteúdo.

Não comente ausência de arquivos — se a pasta estiver vazia ou não existir, avance direto para o Passo 2.

---

## Passo 1 — Extrair as informações relevantes

Com base nos arquivos lidos, extraia os campos abaixo. Classifique cada campo internamente como **confirmado** (dado presente nos arquivos) ou **em aberto** (ausente ou incompleto). Não exiba essa classificação para a usuária — use-a apenas para montar as perguntas do Passo 2.

### Identidade da marca
- Nome do cliente
- Produto ou serviço principal
- Diferencial percebido
- Público real e tipo de mercado (B2B ou B2C)
- Tom de voz em uma frase
- Vocabulário que usa
- Vocabulário que evita
- O que a marca nunca faria nas redes

### Sistema visual
- Paleta de cores (hex se disponível)
- Tipografia (nome da fonte ou estilo)
- Estilo de imagem predominante no feed
- Referências de feed aprovadas
- Restrições visuais

### Estratégia de conteúdo
- Objetivo atual das redes
- Canais prioritários e frequência de publicação
- Pilares editoriais
- Formatos prioritários
- O que já foi testado e não funcionou
- Sazonalidades e datas fixas

---

## Passo 2 — Pausar e perguntar (se necessário)

Se houver campos em aberto, envie **todas as perguntas em uma única mensagem**, organizada por bloco. Aguarde a resposta da usuária antes de continuar — não retome o processo antes de receber.

Se todos os campos estiverem confirmados pelos arquivos, pule este passo sem mencioná-lo.

**Formato da mensagem de perguntas:**

```
Para completar o DNA de [Cliente], preciso das seguintes informações:

**Identidade**
- [pergunta sobre campo em aberto]

**Visual**
- [pergunta sobre campo em aberto]

**Estratégia**
- [pergunta sobre campo em aberto]

Responda tudo em uma única mensagem e eu gero o DNA na sequência.
```

---

## Passo 3 — Gerar o DNA.md

Com todos os campos completos, salve o arquivo em:
```
projetos\[cliente]\DNA.md
```

Use exatamente esta estrutura:

```markdown
# DNA de Marca — [Nome do Cliente]
_Gerado em: [data]_

---

## Identidade da marca

**Nome do cliente:** [nome]
**Produto ou serviço principal:** [resposta]
**Diferencial percebido:** [resposta]
**Público real e tipo de mercado:** [resposta]
**Tom de voz:** [frase]
**Vocabulário que usa:** [lista]
**Vocabulário que evita:** [lista]
**O que a marca nunca faria nas redes:** [resposta]

---

## Sistema visual

**Paleta de cores:**
- Primária: [cor] (#hex se disponível)
- Secundária: [cor] (#hex se disponível)
- Neutros: [cores de apoio]

**Tipografia:** [resposta]
**Estilo de imagem:** [resposta]
**Referências de feed aprovadas:** [resposta]
**Restrições visuais:** [resposta]

---

## Estratégia de conteúdo

**Objetivo atual das redes:** [resposta]
**Canais prioritários e frequência:** [resposta]

**Pilares editoriais:**
1. **[Nome do Pilar]** — [descrição]
2. **[Nome do Pilar]** — [descrição]
3. **[Nome do Pilar]** — [descrição]

**Formatos prioritários:** [lista em ordem de prioridade]
**O que não funcionou:** [resposta]
**Sazonalidades e datas fixas:** [resposta]

---

## Instruções para IA

Antes de produzir qualquer conteúdo para [Nome do Cliente], leia este arquivo inteiro.

- **Tom:** [instrução direta sobre como soar]
- **Visual:** [instrução sobre paleta, estilo de imagem e tipografia]
- **Pilares:** todo post deve estar ancorado em um dos pilares definidos acima
- **Restrições:** nunca usar [vocabulário vetado] nem produzir [comportamentos vetados]
- **Objetivo:** cada peça deve contribuir para [objetivo atual das redes]

_Este arquivo deve ser atualizado sempre que houver mudança de estratégia, paleta ou posicionamento._
```

---

## Passo 4 — Confirmação de entrega

Ao finalizar, informe o arquivo gerado com caminho clicável:

```
DNA de [Cliente] gerado com sucesso.

📄 DNA.md → projetos\[cliente]\DNA.md
```

---

## Atualização de DNA existente

Quando o gatilho for "atualize o dna" + nome do cliente:

1. Leia o `DNA.md` existente em `projetos\[cliente]\DNA.md`
2. Identifique quais campos são afetados pelas alterações informadas
3. Atualize **apenas esses campos** — não reescreva o que não mudou
4. Salve o `DNA.md` atualizado no mesmo caminho
5. Confirme o que foi alterado na mensagem de entrega

---

## O que esta skill NÃO faz

- Não produz posts, captions, roteiros ou calendários de conteúdo
- Não faz auditoria de peças prontas
- Não cria pastas de clientes ou estruturas de projeto
- Não acessa canais, perfis ou plataformas externas
- Não interpreta métricas ou dados de performance
