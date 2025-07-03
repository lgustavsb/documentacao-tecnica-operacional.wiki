# 📄 Documentação de Especificação Técnica e Operacional

Esta Wiki guarda os artefatos de **todas as features**, mas a navegação principal exibe **apenas os produtos**.  
Cada produto possui a sua própria página, onde as features ficam listadas.

---

| Guia de Processo | [Proposta – Documento Técnico & Operacional](Proposta-Documento-Operacional) |
|------------------|------------------------------------------------------------------------------|

---

## 🌐 Navegação rápida
| Produto | Owner (Delivery) | PMO (Documento) |
|---------|------------------|-----------------|
| **[FaceSign](FaceSign)** | Andrez Rodrigues | Leandro |
| **[Supervirtual](Supervirtual)** | Andrez Rodrigues | Leandro |
| **[CeasaDigital](CeasaDigital)** | Andrez Rodrigues | Leandro |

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