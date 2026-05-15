# Workflow: X-RAY-DELIVERY - Integrações e Empacotamento

## Objetivo
Orquestrar integrações MCP (Model Context Protocol) e pipelines de entrega para diversas plataformas como Linear, Notion e GitHub. Otimizar o empacotamento e a distribuição de skills e artefatos.

## ICP (Ideal Customer Profile)
Tech operators, DevOps, project coordinators.

## Fases do Workflow

### Fase 1: Definição da Entrega (What)
*   **O Quê:** Especificação do que será entregue (skill, artefato, documento) e para qual plataforma.
*   **Como:** Interação com o usuário para definir o formato de saída, metadados e destino da entrega.
*   **Output:** Brief detalhado da entrega, incluindo requisitos técnicos e de plataforma.

### Fase 2: Empacotamento (How)
*   **O Quê:** Preparação do conteúdo para o formato de entrega específico.
*   **Como:** Utiliza skills de empacotamento (`xray-delivery-packager-v1`) para converter, comprimir e organizar os arquivos conforme as especificações da plataforma de destino.
*   **Output:** Pacote de entrega pronto para upload ou integração.

### Fase 3: Orquestração MCP e Integração (Where)
*   **O Quê:** Conexão com as plataformas de destino e orquestração da entrega.
*   **Como:** Skills de integração (`xray-delivery-linear-v1`, `xray-delivery-notion-v1`, `xray-delivery-publish-v1`) para interagir com as APIs das plataformas, gerenciar autenticação e monitorar o status da entrega.
*   **Output:** Conteúdo publicado ou integrado na plataforma de destino.

### Fase 4: Verificação e Publicação (Why)
*   **O Quê:** Verificação da integridade da entrega e confirmação da publicação.
*   **Como:** Skills de validação pós-entrega e registro de logs. Pode incluir a criação de releases no GitHub.
*   **Output:** Confirmação de entrega bem-sucedida e logs de auditoria.

## Skills Envolvidas (Exemplos)
*   `xray-delivery-linear-v1`
*   `xray-delivery-publish-v1`
*   `xray-delivery-packager-v1`
*   `xray-delivery-notion-v1`

## Pontos de Controle
*   Conformidade do pacote com as especificações da plataforma.
*   Sucesso da integração com as APIs de destino.
*   Integridade e acessibilidade do conteúdo entregue.
*   Registro completo das operações de entrega.

## Interdependências
*   Recebe artefatos de `X-RAY-FORGE` e documentos de `X-RAY-DOCS`.
*   Pode ser acionado por `X-RAY-EXECUTIVE` para a distribuição de relatórios e planos.
