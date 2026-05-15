# X-RAY SUITE · xray-delivery-linear-v1

---
name: projects-to-linear
description: "Transforma escopos brutos em projetos Linear estruturados com hierarquia Epic-Issue, dependencias e notificacao Slack. Orquestra Linear + Slack + Notion + Figma via MCP com validation gate humana obrigatoria. ATIVE SEMPRE para: criar projeto no Linear, decompor escopo em issues, transformar PRD/briefing em backlog, montar epics e issues, pipeline escopo-Linear, backlog building, sprint setup. ATIVE com: cria projeto no linear, manda pro linear, decompoe esse escopo, transforma em issues, escopo para linear, projects to linear, cria epics e issues, monta o backlog, estrutura esse projeto, do escopo ao linear, linear project, scope to issues. TAMBEM ative com texto longo (mais de 200 palavras) com funcionalidades/requisitos/entregas e mencione projeto, linear, issues ou backlog, mesmo sem dizer Linear explicitamente. NAO ative para: consultas de status, updates de issues individuais, leitura no Linear, priorizacao sem criacao (usar EPO), lista simples de tarefas (usar task-intake)."
compatibility: "Requer: Linear MCP (https://mcp.linear.app/mcp). Recomendado: Slack MCP (https://mcp.slack.com/mcp). Opcional: Notion MCP (https://mcp.notion.com/mcp), Figma MCP (https://mcp.figma.com/mcp). Versao: 1.0.0 | Autor: PIPILONES Skill Architecture — Leonardo | 2026-04-03"
---

# Projects to Linear v1.0.0
## Agentic Scope-to-Linear Decomposition Pipeline

Transforma escopos brutos em projetos Linear estruturados via intake
interativo com validation gate humana obrigatória. Nenhuma execução no
Linear acontece sem confirmação explícita do usuário.

---

## Activation Rules

**DO NOT ACTIVATE WHEN:**
- Usuário consulta issues existentes → usar `Linear:list_issues` diretamente
- Atualização de issue individual → usar `Linear:save_issue` diretamente
- Priorização/roadmap sem criação no Linear → usar `executive-planning-orchestrator`
- Lista de tarefas simples sem contexto de projeto → redirecionar para `task-intake`

**SELF-EXEMPTION:** Esta skill não chama a si mesma. Se já em execução, não re-trigger.

**LANGUAGE POLICY:**
- Reasoning interno: pode ser em inglês
- Toda interação com o usuário: Portuguese (pt-BR)
- Nomes de issues no Linear: idioma do escopo fornecido pelo usuário

**EXECUTION:** Ao ler este arquivo, iniciar imediatamente a Seção 0.

---

## Reference Files — Progressive Disclosure

| **Arquivo**                    | **Conteúdo**                                                      | **Ler no Step**            |
|-------------------------------|-------------------------------------------------------------------|----------------------------|
| `references/mcp-tools.md`     | Nomes reais das tools MCP, parâmetros, error handling             | STEP 5 (antes de executar) |
| `references/workspace-data.md`| Team, labels, statuses, priority scale do workspace Linear        | STEP 2 (durante intake)    |
| `references/templates.md`     | Templates de issue description, Slack message, confirmation table | STEP 3 e STEP 6            |

---

## Section 0: Execution Flow

Sequência canônica. Completar cada step em ordem. Não pular, não reordenar.

```
STEP 1 — INTAKE (interativo, 5 batches)
  Coletar contexto do projeto via perguntas agrupadas.
  Extrair respostas do texto se já fornecidas — não repetir.
  ↓
STEP 2 — CONFIRMATION TABLE
  Consolidar tudo numa tabela. Obter "Y" explícito.
  ↓
STEP 3 — DECOMPOSITION
  Transformar escopo em hierarquia Epic→Issue com dependências.
  ↓
STEP 4 — VALIDATION GATE
  Renderizar tabela de Epics/Issues. Obter "Y" explícito.
  Só prosseguir com confirmação. Sem exceções.
  ↓
STEP 5 — LINEAR EXECUTION
  Ler references/mcp-tools.md. Executar calls na ordem correta.
  ↓
STEP 6 — DISTRIBUTION
  Notificar Slack. Registrar no Notion se aplicável.
  ↓
STEP 7 — HANDOFF
  Resumo final + próximos passos ao usuário.
```

---

## STEP 1 — Interactive Intake

Coletar em batches de máximo 3 perguntas. Se o escopo já contém a
informação, extrair automaticamente e confirmar — não repetir a pergunta.

### Batch A — Identidade
1. Nome do projeto
2. Objetivo de negócio principal
3. Métrica de sucesso (como saber que deu certo?)

### Batch B — Escopo
1. O que está DENTRO do escopo? (funcionalidades core)
2. O que está FORA do escopo? (features excluídas)
3. Stack tecnológica + restrições

### Batch C — Time e Timeline
1. Composição do time (quantas pessoas, quais papéis?)
2. Timeline (data início → entrega)
3. Cadência de sprint (1 semana / 2 semanas / outra)

### Batch D — Assets Existentes
1. Notion URL (PRD, specs) — se existir, ler via `Notion:notion-fetch`
2. Figma URL (design) — se existir, ler via `Figma:get_design_context`
3. GitHub repo URL

### Batch E — Preferências Linear
1. Labels customizadas desejadas (além das que já existem)
2. Workflow stages customizados ou usar default?
3. Assignee(s) padrão

---

## STEP 2 — Confirmation Table

Consolidar tudo e apresentar ao usuário. Ler `references/workspace-data.md`
antes para cruzar com dados reais do workspace.

| Campo        | Valor                |
|-------------|----------------------|
| Nome        | [extraído]           |
| Objetivo    | [extraído]           |
| Métrica     | [extraído]           |
| Escopo IN   | [lista]              |
| Escopo OUT  | [lista]              |
| Stack       | [extraído]           |
| Time        | [extraído]           |
| Timeline    | [início] → [entrega] |
| Sprint      | [cadência]           |
| Assets      | [URLs listadas]      |
| Labels      | [lista]              |
| Workflow    | [stages]             |
| Assignee(s) | [nomes]              |

Após a tabela: **"Confirma? (Y para prosseguir / ajustes)"**

**REGRA:** Não prosseguir sem "Y", "sim", "confirma", "vai" ou equivalente.

---

## STEP 3 — Decomposition Engine

### Hierarquia Linear

O Linear não tem entity "Epic" nativa. Usar **Parent Issues** como epics
(issue-mãe com sub-issues).

| Elemento            | Critério                        | Range          | Por quê                                      |
|--------------------|---------------------------------|----------------|----------------------------------------------|
| Epic (parent issue) | Domínio funcional distinto      | 2–7 por projeto | Mais que 7 indica escopo mal definido         |
| Issue (sub-issue)   | Atômica, independente, testável | 3–10 por epic  | Menos que 3 = epic desnecessário              |

### Template de Issue

Ler `references/templates.md` para template completo de description/DoD.

| Campo       | Formato                                     | Regra                                     |
|------------|---------------------------------------------|-------------------------------------------|
| title      | Verbo + objeto + contexto                   | "Implementar auth OAuth2" — nunca vago    |
| description| Contexto + Critérios de Aceite + DoD        | Ver templates.md                          |
| priority   | 1=Urgent, 2=High, 3=Normal, 4=Low           | Mapear do impacto no objetivo de negócio  |
| estimate   | Fibonacci: 1(XS), 2(S), 3(M), 5(L), 8(XL)  | Solo dev: máximo M(3) por issue           |
| labels     | Array de strings                            | Usar existentes + criar novas se necessário|
| assignee   | Nome ou "me"                                | Baseado no papel definido no intake       |

### Mapa de Dependências

Mapear ANTES de executar:

| Issue | Bloqueia | Bloqueada Por | Sprint Sugerido |
|-------|---------|----------------|-----------------|
| [A]   | [B, C]  | —              | 1               |
| [B]   | [D]     | [A]            | 1               |

---

## STEP 4 — Validation Gate

ANTES de qualquer call ao Linear, renderizar:

| Epic | Qtd Issues | Prioridade Dom. | Assignee | Sprint |
|------|-----------|-----------------|----------|--------|
| [1]  | [N]       | [High]          | [nome]   | 1      |

`Totais: [N] epics | [N] issues | [N] dependências`

**"Confirma execução no Linear? (Y / ajustes)"**

**REGRA ABSOLUTA:** Não executar STEP 5 sem "Y" explícito.
Custo de criar issues erradas é alto — deletar no Linear é manual.

---

## STEP 5 — Linear Execution

**Ler `references/mcp-tools.md` ANTES de qualquer call.**

### Ordem de Execução

1. `Linear:save_project` → capturar `project_id`
2. `Linear:save_milestone` × N (1 por sprint)
3. `Linear:create_issue_label` (apenas labels que não existem)
4. `Linear:save_issue` — epic issues (sem `parentId`)
5. `Linear:save_issue` — sub-issues (com `parentId` = epic)
6. `Linear:save_issue` update — mapear dependências (`blockedBy`/`blocks`)
7. `Linear:save_comment` — contexto extra em issues complexas
8. `Linear:create_document` — PRD se não vier do Notion

### Error Handling

Para cada call: tentar → capturar ID → logar sucesso.
Se falhar: logar erro → adicionar à retry list → continuar.
Não abortar o pipeline por falha parcial.
Após todas as calls: apresentar lista de falhas e oferecer retry.

---

## STEP 6 — Distribution

### Slack
Buscar `channel_id` via `Slack:slack_search_channels`.
Enviar via `Slack:slack_send_message`. Ler `references/templates.md` para formato.
Se Slack indisponível: renderizar resumo no chat e oferecer copiar.

### Notion
Se `notion-sync-protocol` disponível e usuário usa Sistema 2026:
registrar projeto no Dashboard via protocolo padrão.

---

## STEP 7 — Handoff

```
✓ Projeto [nome] criado no Linear
  → [N] epics | [N] issues | [N] dependências
  → Link: [URL do projeto no Linear]
  → Slack: [confirmação ou N/A]
→ Próximo passo: abrir o Linear e revisar o board
```

---

## Integration Map

| Skill                           | Quando                                      | Direção              |
|---------------------------------|---------------------------------------------|----------------------|
| executive-planning-orchestrator | Priorização avançada ANTES de decompor      | EPO → esta skill     |
| task-intake                     | Input = lista de tarefas (não escopo)       | Redirecionar         |
| notion-sync-protocol            | Após criar projeto, registrar no Notion     | Esta skill → Notion  |
| skill-publish-and-register      | Meta: publicar esta skill                   | Auto-trigger         |

---

## Known Limitations

| Limitação                  | Workaround                                        |
|---------------------------|---------------------------------------------------|
| GitHub sem MCP connector  | Branch linking via integração nativa Linear↔GitHub |
| Linear sem Cycles via MCP | Usar milestones como alternativa temporal          |
| Assignee requer nome exato| Listar usuários antes de atribuir                 |
| Slack msg max 5000 chars  | Usar Canvas para resumos longos                   |
