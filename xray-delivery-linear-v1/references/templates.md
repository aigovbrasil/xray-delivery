# Templates — projects-to-linear

Ler este arquivo no STEP 3 (issue descriptions) e STEP 6 (Slack message).

---

## Template: Issue Description

Usar para todas as issues criadas no Linear. Adaptar conforme complexidade.

```markdown
## Contexto
[1–2 frases explicando por que esta issue existe e qual problema resolve]

## O que fazer
[Descrição clara e objetiva da tarefa. Verbo no infinitivo.]

## Critérios de Aceite
- [ ] [Critério verificável 1]
- [ ] [Critério verificável 2]
- [ ] [Critério verificável 3]

## Definition of Done
- [ ] Código revisado (PR aprovado)
- [ ] Testes passando
- [ ] Documentação atualizada (se aplicável)
- [ ] Deploy em staging validado

## Links
- Notion: [URL se existir]
- Figma: [URL se existir]
- Related issues: [IDs]
```

---

## Template: Epic Description (Parent Issue)

```markdown
## Objetivo do Epic
[1 parágrafo: o que este domínio funcional entrega e por quê importa]

## Issues Incluídas
[Listar sub-issues — o Linear preenche automaticamente, mas deixar nota]

## Critério de Conclusão
[O epic está done quando: ...]

## Dependências Externas
[Outros epics ou sistemas que este depende]
```

---

## Template: Slack Notification

Usar no STEP 6 para notificar o channel do projeto.

```
🚀 *Projeto criado no Linear*

*[Nome do Projeto]*
[Objetivo de negócio em 1 linha]

📋 *Estrutura:*
• [N] Epics | [N] Issues | [N] Sprints
• Timeline: [início] → [entrega]
• Sprint: [cadência]

🔗 [Link do projeto no Linear]

_Criado via projects-to-linear pipeline_
```

---

## Template: Confirmation Table (STEP 2)

```markdown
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
| Assets      | [URLs ou N/A]        |
| Labels      | [lista]              |
| Workflow    | [stages ou default]  |
| Assignee(s) | [nomes]              |
```

---

## Template: Validation Gate Table (STEP 4)

```markdown
| # | Epic               | Issues | Prioridade Dom. | Assignee | Sprint |
|---|--------------------|--------|-----------------|----------|--------|
| 1 | [nome do epic]     | [N]    | High            | [nome]   | 1      |
| 2 | [nome do epic]     | [N]    | Normal          | [nome]   | 1–2    |

**Totais:** [N] epics | [N] issues | [N] dependências mapeadas

**"Confirma execução no Linear? (Y / ajustes)"**
```

---

## Template: Handoff Final (STEP 7)

```
✓ Projeto [nome] criado no Linear
  → [N] epics | [N] issues | [N] dependências
  → Link: [URL do projeto]
  → Slack: ✓ Notificado em #[channel] / N/A
  → Notion: ✓ Registrado / N/A

→ Próximo passo sugerido: abrir o Linear, revisar o board e ajustar assignees se necessário.
```
