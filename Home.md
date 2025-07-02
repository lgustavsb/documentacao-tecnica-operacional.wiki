# 📄 Documentação de Especificação Técnica e Operacional

Esta Wiki guarda os artefatos de **todas as features**, mas a navegação principal exibe **apenas os produtos**.  
Cada produto possui a sua própria página, onde as features ficam listadas.

---

## 🌐 Navegação rápida
| Produto | Owner (Delivery) | PMO (Documento) |
|---------|----------|------------------|-----------------|
| **[Supervirtual](Supervirtual)** | Andrez Rodrigues | Leandro Gujev |
| **[Produto B](Produto_B)** | <responsável> | <PMO> |
| **[Produto C](Produto_C)** | … | … |

> • Clique no **produto** para ver a lista completa de features.  
> • Clique na **feature** para abrir seus artefatos (Documento Técnico, checklists e prompts).

---

## 📑 Modelos (Questionários & Prompts)

| Tipo | Link |
|------|------|
| Questionário PMO | [Templates — Questionários & Prompts](Templates-—-Questionários-&-Prompts#questionário-pmo) |
| Questionário Front-End | …#questionário-front-end |
| Questionário Back-End | …#questionário-back-end |
| Questionário QA | …#questionário-qa |
| Questionário Infra / DevOps | …#questionário-infra--devops |
| Prompt Doc Builder (gera Documento Técnico) | …#prompt-doc-builder |
| Prompts Story & Task Builder (FE, BE, QA, Infra) | …#prompts-story--task-builder |

---

## 📋 Fluxo resumido por feature

```mermaid
flowchart LR
    A[Questionário PMO] --> B[Prompt Doc Builder]
    B --> C[Documento Técnico]
    C --> D["Questionário Técnico (FE • BE • QA • Infra)"]
    D --> E[Prompts Story & Task Builder]
    E --> F[Stories & Tasks]

> *O acompanhamento de status (To Do, In Progress, Done) continua no Azure DevOps.  
> Aqui focamos apenas na documentação.*  