# 📑 TEMPLATES — Questionários & Prompts

> **Regra de ouro:** mantenha estes modelos aqui;  
> nas páginas de cada feature basta criar um link para a seção correspondente.  
> Exemplo de link:  
> `Veja o [Questionário Front-End](../Templates#questionário-front-end).`

---

## 1. Questionário PMO
<details>
<summary>📝 Ver modelo</summary>

```markdown
# 📝 Questionário PMO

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
``` 
</details>

## 2. Questionários Técnicos

2.1 Questionário Front-End <a id="questionário-front-end"></a>
<details>
<summary> 🎨 Ver modelo</summary>

```markdown
# 🎨 Questionário Front-End

1. Arquitetura / estado global necessário?
2. Componentes reutilizáveis?
3. Estratégias de performance (lazy-load, code-split)?
4. Acessibilidade (WCAG 2.2) ou i18n afetados?
5. Dependência de design tokens / Design System?
```
</details>

2.2 Questionário Back-End <a id="questionário-back-end"></a>
<details>
<summary> 🛠 Ver modelo</summary>

```markdown
# 🛠 Questionário Back-End

1. Endpoints novos? Liste-os.
2. Contrato OpenAPI + mock publicado? URL:
3. Requisitos de autenticação/autorização:
4. Expectativa de throughput / latência:
5. Migrações de banco ou versionamento?
```
</details>

2.3 Questionário QA <a id="questionário-qa"></a>
<details>
<summary> 🔍 Ver modelo</summary>

```markdown
# 🔍 Questionário QA

1. Cenários de teste críticos?
2. Cobertura mínima (unit, integration, E2E)?
3. Ferramentas de mock/stub necessárias?
4. Critérios de regressão impactados?
```
</details>

2.4 Questionário Infra / DevOps <a id="questionário-qa"></a>
<details>
<summary> ⚙️ Ver modelo</summary>

```markdown
# ⚙️ Questionário Infra / DevOps

1. Feature flag ou toggle necessário?
2. Observabilidade (logs, métricas, tracing) configurada?
3. Estratégia de rollback (blue/green, canary)?
4. Pipeline CI/CD impactado?
```
</details>

## 3. Prompt Doc Builder
<details>
<summary>🤖 Ver modelo</summary>

```markdown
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
```
</details>

## 🤖 4. Prompts Story & Task Builder

Cada domínio gera seu backlog usando as respostas do respectivo questionário técnico.

4.1 Front-End
<details>
<summary> 🚀 Ver modelo</summary>

```markdown
Gere stories INVEST e tasks de até 4 h para o **Front-End** da feature <Nome> do produto <Produto>, usando:

- Documento Técnico aprovado (link interno)
- Respostas do Questionário Front-End
- Stack: Angular 19
```
</details>

4.2 Back-End
<details>
<summary> 🚀 Ver modelo</summary>

```markdown
Gere stories INVEST e tasks de até 4 h para o **Back-End** (.NET 6 + Dapper) da feature <Nome>, usando:

- Documento Técnico
- Respostas do Questionário Back-End
```
</details>

4.3 QA
<details>
<summary> 🚀 Ver modelo</summary>

```markdown
Gere plano de testes (stories QA) e tasks ≤ 4 h, considerando:

- Documento Técnico
- Respostas do Questionário QA
- Critérios de aceite já definidos

```
</details>

4.4 Infra / DevOps
<details>
<summary> 🚀 Ver modelo</summary>

```markdown
Gere stories INVEST e tasks ≤ 4 h para **Infra / DevOps**, usando:

- Documento Técnico
- Respostas do Questionário Infra / DevOps
- Estrutura de pipeline e deploy atual
```
</details>