# 📑 Templates — Questionários & Prompts

> **Modelos únicos** usados em todas as features.  
> Edite apenas aqui; nas páginas de feature basta linkar para as seções correspondentes.

---

## 🔶 1. Questionário PMO
<details><summary>📝 Ver modelo</summary>

```markdown
# ✅ Questionário PMO

## ▸ Funcional
1. Descreva a funcionalidade em uma frase:
2. Qual dor de negócio resolve?
3. Quais métricas/KPIs são afetados?
4. Premissas e restrições conhecidas:
5. Riscos iniciais identificados:

## ▸ Interface / Layout
6. A funcionalidade impacta tela existente? (sim/não)
7. Precisa de **novo layout**? (sim/não)
8. Liste campos ou componentes obrigatórios:
9. Há prints ou referências? (links ou anexos)
</details>
🔶 2. Questionário Técnico de Refinamento
<details><summary>🛠️ Ver modelo</summary>
markdown
Copiar
Editar
# 🛠️ Questionário Técnico de Refinamento

## ▸ Front-End
1. Arquitetura/estado global necessário?
2. Componentes reutilizáveis?
3. Impacto em performance (lazy-load, code-split)?
4. Acessibilidade ou i18n afetados?

## ▸ Back-End
1. Endpoints novos? Quais?
2. Contrato OpenAPI com mock publicado? URL:
3. Requisitos de segurança (auth/z):
4. Estimativa de carga/latência:

## ▸ QA
1. Cenários críticos identificados?
2. Cobertura mínima unit/E2E prevista?
3. Ferramentas de mock/stub necessárias?

## ▸ Infra / DevOps
1. Feature flag necessária?
2. Logs, métricas, tracing configurados?
3. Política de rollback (blue/green, canary)?

## ▸ Observações Gerais
Dependências, riscos ou dúvidas adicionais:
</details>
🔶 3. Prompt Doc Builder
<details><summary>🤖 Ver modelo</summary>
markdown
Copiar
Editar
# Prompt Doc Builder

Você é um engenheiro de software responsável por gerar um **Documento de Especificação Técnica e Operacional**.

- Descrição da funcionalidade: <resposta PMO-1>
- Contexto e problema: <resposta PMO-2>
- Premissas: <resposta PMO-4>
- Regras de negócio: <…>
- Critérios de aceite: <…>
- Riscos: <resposta PMO-5>
- Fora de escopo: <…>

Precisa de novo layout? <sim/não>

Se **sim**, gere um bloco adicional “Prompt IA de Layout” com:
• Lista de campos/componentes (PMO-8)  
• Referências visuais (PMO-9)  
• Regras de validação e estilo
</details>
🔶 4. Prompt Backlog Builder
<details><summary>🤖 Ver modelo</summary>
markdown
Copiar
Editar
# Prompt Backlog Builder

Gere **stories INVEST** e **tasks ≤ 4 h** para a feature <Nome> do produto <Produto>, considerando:

- Documento Técnico aprovado (link interno)
- Respostas do Questionário Técnico (todas as seções)
- Stack: FE (Angular 19), BE (.NET 6 + Dapper), DB SQL Server
- Dependências listadas nas Observações Gerais
- Equipe disponível e capacidade de sprint
</details> ```