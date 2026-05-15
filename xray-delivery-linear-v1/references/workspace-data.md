# Workspace Data — projects-to-linear

Ler este arquivo no STEP 2 para cruzar intake com dados reais do workspace.
Este arquivo é um template — popular com dados reais via `Linear:list_teams`,
`Linear:list_users`, `Linear:list_issue_labels` antes de usar.

---

## Como Popular Este Arquivo (Runtime)

No início do STEP 2, executar as seguintes calls para obter dados reais:

```
1. Linear:list_teams        → preencher seção Teams abaixo
2. Linear:list_users        → preencher seção Users abaixo
3. Linear:list_issue_labels → preencher seção Labels abaixo
4. Linear:list_issue_statuses → preencher seção Statuses abaixo
```

---

## Teams (popular em runtime)

| Team ID | Team Name | Default |
|---------|-----------|---------|
| [buscar via list_teams] | [nome] | ✓ |

---

## Users (popular em runtime)

| User ID | Nome | Email | Role |
|---------|------|-------|------|
| [buscar via list_users] | [nome] | [email] | [role] |

---

## Labels Existentes (popular em runtime)

| Label ID | Nome | Cor |
|----------|------|-----|
| [buscar via list_issue_labels] | [nome] | [hex] |

---

## Issue Statuses (popular em runtime)

| Status ID | Nome | Tipo |
|-----------|------|------|
| [buscar via list_issue_statuses] | [nome] | triage/backlog/started/completed/cancelled |

---

## Priority Scale (estático)

| Valor | Label       | Usar quando                          |
|-------|-------------|--------------------------------------|
| 1     | Urgent      | Bloqueante, impacto direto no usuário|
| 2     | High        | Core do MVP, sem isso não entrega    |
| 3     | Normal      | Importante mas não bloqueante        |
| 4     | Low         | Nice-to-have, pós-MVP                |

---

## Estimate Scale — Fibonacci (estático)

| Pontos | Tamanho | Horas estimadas (referência) |
|--------|---------|-------------------------------|
| 1      | XS      | < 2h                          |
| 2      | S       | 2–4h                          |
| 3      | M       | 4–8h (1 dia)                  |
| 5      | L       | 2–3 dias                      |
| 8      | XL      | 1 semana                      |

Regra solo dev: máximo M(3) por issue. Se maior, quebrar em sub-issues.
