## 1. Visão Geral

Esta proposta define um **modelo leve e colaborativo** de documentação técnica e operacional, adequado para nosso ritmo de startup. O fluxo privilegia rapidez, clareza e independência entre áreas, mantendo o documento em **GitHub Wikis** como fonte única.

## 2. Objetivo Geral

- Padronizar a coleta e o refinamento de requisitos.
- Reduzir o tempo entre ideia e backlog pronto.
- Gerar artefatos técnicos claros, concisos e **vivos**.
- Permitir detalhamento visual (layouts) via IA quando necessário.

## 3. Visão por Fases

| Fase | Objetivo‑chave | Artefato de saída | Responsáveis‑centrais |
| --- | --- | --- | --- |
| **Fase 1 – Documento Técnico V0** | Consolidar requisitos, contexto, premissas, riscos e esboço de layout | `Doc V0` no GitHub Wiki | PMO (+ UX/UI para layouts) |
| **Fase 2 – Backlog** | Quebrar a V0 em *Stories* INVEST e *Tasks* ≤ 4 h, já estimadas | Tabelas de backlog anexadas ao Wiki | Devs, QA, UX, Infra (PMO facilita) |

> O documento V0 não contém backlog detalhado. A decomposição ocorre somente após a validação técnica, evitando retrabalho.
> 

---

## 3. Fluxo Operacional Proposto

```mermaid
flowchart TD
    A[Kick-off com Cliente] --> B[Questionário PMO]
    B --> C[Prompt “Doc Builder”]
    C --> D["Geração de Layouts (opcional)"]
    D --> E[Documento Técnico V0 no Wiki]
    E --> F["Apresentação para Validação Colaborativa (Squad)"]
    F --> G[Questionários Técnicos dos Devs]
    G --> H[Prompt “Storys & Tasks Builder”]
    H --> I[Storys & Tasks Estimadas] 
    I --> J["Publicação na pasta da Feature (GitHub Wiki)"]
```

## 5. Etapas Detalhadas

### 5.1 Kick‑off com Cliente

- Captura de necessidades (call, reunião ou texto). Se possível, transcrição automática.

### Questionário PMO → Prompt “Doc Builder”

- PMO preenche um questionário (funcionais, não‑funcionais, premissas, restrições, interface).
- O checklist alimenta o **prompt Doc Builder**, que gera o **Documento Técnico V0** já estruturado.

### 5.3 Geração e Anexação de Layouts (Opcional)

- Se houver mudanças de UI, usar **V0.dev** ou outra IA, anexar PNG/JPG/SVG ao Wiki.

### 5.4 Apresentação para Validação Colaborativa (Squad)

- Apresentação com Leitura crítica do V0 pelo time inteiro.
- Atualizações, inclusão de riscos e pontos cegos.

### 5.5 Questionário Técnico dos Devs

- Cada domínio preenche seu checklist (BE, FE, QA, Infra, UX).
- Exemplo de itens: contrato API definido? mocks gerados? impactos em performance? LGPD? acessibilidade?

### 5.6 Prompt “Storys & Tasks Builder”

- Entradas: Doc V0 validado + questionário dos devs.
- Saída: *Stories* INVEST e *Tasks* ≤ 4 h, já estimadas.

### 5.7 Publicação Final

- Doc V0 + backlog exportado (Markdown/CSV) salvos na **pasta da Feature** no GitHub Wiki.
- Link único compartilhado com stakeholders.

---

## 6. Benefícios

- **Agilidade:** backlog só nasce após validação técnica, evitando retrabalho.
- **Clareza:** documento e backlog versionados no GitHub Wiki.
- **Independência:** FE/BE trabalham em paralelo com mocks/contratos claros.
- **Escalabilidade:** prompts e checklists podem ser refinados sem alterar o fluxo.

---

### ℹ️ Nota sobre o padrão **INVEST**

> **INVEST** é um acrônimo usado para avaliar a qualidade de uma *user story*:
> - **I**ndependente — pode ser desenvolvida sem depender de outras stories.  
> - **N**egociável — detalhes podem ser discutidos e ajustados com o time.  
> - **V**aliosa — entrega valor claro ao usuário ou ao negócio.  
> - **E**stimável — escopo suficientemente claro para receber uma estimativa.  
> - **S**ucinta (*Small*) — pequena o bastante para caber em uma iteração curta.  
> - **T**estável — possui critérios de aceite mensuráveis.

---
