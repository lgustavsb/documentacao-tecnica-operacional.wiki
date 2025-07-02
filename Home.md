# 📄 Documentação de Especificação Técnica e Operacional

Esta Wiki centraliza **checklists, prompts e documentos técnicos** de todos os produtos da empresa.  
É privada; apenas PMOs e colaboradores internos têm acesso.

---

## 🌐 Navegação rápida
| Produto | Features | Owner (Delivery) | PMO (Documento) |
|---------|----------|------------------|-----------------|
| **[Supervirtual](Supervirtual)** | • [Refatoração Supervirtual](Supervirtual/Refatoracao_Supervirtual) | **Andrez Rodrigues** | **Leandro Gujev** |


> • Clique no **produto** para ver a lista completa de features.  
> • Clique na **feature** para abrir seus artefatos (Documento Técnico, checklists e prompts).

---

## 🧩 Templates (modelos únicos)

| Tipo | Link |
|------|------|
| ✅ Checklist PMO | [TEMPLATE – Checklist PMO](TEMPLATE-Checklist-PMO) |
| 🛠️ Checklist Técnico | [TEMPLATE – Checklist Técnico](TEMPLATE-Checklist-Técnico) |
| 🤖 Prompt Doc Builder | [TEMPLATE – Prompt Doc Builder](TEMPLATE-Prompt-Doc-Builder) |
| 🤖 Prompt Backlog Builder | [TEMPLATE – Prompt Backlog Builder](TEMPLATE-Prompt-Backlog-Builder) |

---

## 📋 Fluxo resumido por feature

```mermaid
flowchart LR
    A[Checklist PMO] --> B[Prompt Doc Builder]
    B --> C[Documento Técnico]
    C --> D["Checklist Técnico (FE • BE • QA • Infra)"]
    D --> E[Prompt Backlog Builder]
    E --> F[Stories & Tasks]