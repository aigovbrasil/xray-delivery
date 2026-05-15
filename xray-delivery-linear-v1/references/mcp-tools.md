# MCP Tools Reference — projects-to-linear

Ler este arquivo no STEP 5, antes de qualquer call ao Linear.
Os nomes das tools MCP diferem da API docs oficial do Linear.

---

## Linear MCP Tools

### Projetos

| Tool MCP                  | Parâmetros principais                                              | Retorna         |
|--------------------------|---------------------------------------------------------------------|-----------------|
| `Linear:save_project`    | `name`, `teamId`, `description`, `targetDate`, `status`            | `project_id`    |
| `Linear:get_project`     | `id`                                                                | projeto completo|
| `Linear:list_projects`   | `teamId` (opcional)                                                 | array projetos  |

### Issues

| Tool MCP              | Parâmetros principais                                                              | Retorna      |
|----------------------|------------------------------------------------------------------------------------|--------------|
| `Linear:save_issue`  | `title`, `description`, `teamId`, `projectId`, `parentId`, `priority`, `estimate`, `labelIds`, `assigneeId` | `issue_id` |
| `Linear:get_issue`   | `id`                                                                               | issue completa|
| `Linear:list_issues` | `teamId`, `projectId`, `filter`                                                    | array issues  |

### Labels

| Tool MCP                     | Parâmetros principais         | Retorna      |
|-----------------------------|-------------------------------|--------------|
| `Linear:create_issue_label` | `name`, `color`, `teamId`     | `label_id`   |
| `Linear:list_issue_labels`  | `teamId`                      | array labels |

### Milestones

| Tool MCP                  | Parâmetros principais                            | Retorna          |
|--------------------------|--------------------------------------------------|------------------|
| `Linear:save_milestone`  | `name`, `projectId`, `targetDate`, `description` | `milestone_id`   |
| `Linear:list_milestones` | `projectId`                                      | array milestones |

### Users e Teams

| Tool MCP             | Parâmetros | Retorna       |
|---------------------|------------|---------------|
| `Linear:list_teams` | —          | array teams   |
| `Linear:list_users` | —          | array users   |
| `Linear:get_team`   | `id`       | team completo |
| `Linear:get_user`   | `id`       | user completo |

### Documentos e Comentários

| Tool MCP                   | Parâmetros principais                          | Retorna  |
|---------------------------|------------------------------------------------|----------|
| `Linear:create_document`  | `title`, `content`, `projectId`                | `doc_id` |
| `Linear:save_comment`     | `issueId`, `body`                              | `comment_id` |

---

## Priority Scale

| Valor | Label   |
|-------|---------|
| 0     | No priority |
| 1     | Urgent  |
| 2     | High    |
| 3     | Normal  |
| 4     | Low     |

---

## Slack MCP Tools

| Tool MCP                       | Uso                                      |
|-------------------------------|------------------------------------------|
| `Slack:slack_search_channels` | Buscar channel_id por nome               |
| `Slack:slack_send_message`    | Enviar mensagem (channel_id + message)   |
| `Slack:slack_create_canvas`   | Criar Canvas para resumos longos (>5000) |

---

## Sequência de IDs — Capturar em Ordem

```
1. list_teams → teamId
2. list_users → assigneeId(s)
3. list_issue_labels → labelIds existentes
4. save_project → projectId
5. save_milestone → milestoneId(s)
6. create_issue_label (novas) → labelIds novos
7. save_issue (epics) → epicIds[]
8. save_issue (sub-issues, com parentId) → issueIds[]
```

Nunca assumir IDs — sempre capturar das responses anteriores.
