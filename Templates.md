# 📑 TEMPLATES — Questionários & Prompts

> **Regra de ouro:** mantenha estes modelos aqui;  
> nas páginas de cada feature basta criar um link para a seção correspondente.  
> Exemplo de link:  
> `Veja o [Questionário Front-End](../Templates#questionário-front-end).`

---

<a id="pmo"></a>
## 1. Questionário PMO 
<details>
<summary>📝 Ver modelo</summary>

```markdown
# 📝 Questionário PMO

1. Identificação Geral
   1. Nome da funcionalidade (frase curta)
   2. Objetivo de negócio / problema resolvido
   3. Principais métricas ou KPIs impactados (ex.: NPS, taxa de adoção, conversão) 
   4. Versão planejada (ex.: v1.0)

2. Premissas & Restrições
   5. Premissas obrigatórias para o sucesso (ex.: tornar variedade campo obrigatório) 
   6. Restrições técnicas ou de negócio conhecidas (ex.: apenas operador pode editar)
   7. Riscos iniciais identificados (ex.: baixa adesão, excesso de feedback irrelevante)

3. Perfis de Usuário & Permissões
   8. Quais perfis serão afetados? (Operador, Comprador PF, Comprador PJ, Outros)
   9. Para cada perfil, indique ações permitidas (criar, editar, excluir, visualizar)

4. Fluxo de Usuário
   10. Pontos de entrada na aplicação (menus, abas, botões) e navegação principal
   11. Passo a passo resumido até a conclusão da ação principal
   12. Variações de fluxo por tipo de usuário (PF × PJ, mobile × desktop)

5. Interface & UX
   13. A funcionalidade altera telas existentes? (sim/não) Se sim, quais?
   14. Precisa de nova tela ou modal? (sim/não)
   15. Componentes ou campos obrigatórios (inputs, selects, upload de imagem, estrela de rating etc.)
   16. Mensagens, rótulos ou textos estáticos que devem aparecer (inclua cópia exata se já existir)
   17. Diferenciação entre Desktop e Mobile (layout, tamanho de ícones, ordenação) 

6. Dados, Validações & Regras de Negócio
   18. Quais dados o usuário deve fornecer? (liste nome, tipo, obrigatoriedade)
   19. Validações específicas (ex.: impedir cadastro duplicado de produto ou variedade) 
   20. Dependências entre campos (ex.: não alterar “Comprador Responsável” após adicionar item) 
   21. Diferenças de campos por perfil (PF × PJ) 

7. Armazenamento, Relatórios & Exibição de Dados
   22. Onde as informações serão salvas? (endpoint, tabela, coleção)
   23. Algum relatório, dashboard ou card deve exibir esses dados? Descreva local e formato.
   24. Precisamos de histórico de versões ou auditoria? (sim/não)

8. Integrações & APIs
   25. APIs novas ou já existentes que serão consumidas/expostas
   26. Necessidade de autenticação ou chave específica?
   27. Eventos ou webhooks para comunicação entre serviços?

9. Métricas de Produto & Telemetria
   28. Eventos de analytics a registrar (ex.: clique em botão, quantidade de estrelas) 
   29. Indicadores de sucesso (ex.: % compradores com lista preenchida) 

10. Critérios de Aceite & Testes
   30. Lista de critérios de aceite mensuráveis (Gherkin ou checklist)
   31. Cobertura de testes necessária (unitário, integração, E2E)
   32. Cenários críticos de regressão (mobile, perfis, duplicidade)

11. Aprovação & Stakeholders
   33. Nome e função do solicitante
   34. Responsável pela elaboração / análise técnica
   35. Quem aprova a entrega final (nome, cargo)

Como usar
  - Quanto mais completo, menor o retrabalho na etapa de detalhamento técnico.
  - Adapte, adicione ou remova perguntas conforme a complexidade da feature.
``` 
</details>

## 2. Questionários Técnicos

<a id="frontend"></a>
### 2.1 Questionário Front-End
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

<a id="backend"></a>
### 2.2 Questionário Back-End 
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

<a id="qa"></a>
### 2.3 Questionário QA 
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

<a id="infra-devops"></a>
### 2.4 Questionário Infra / DevOps 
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

## 4. Prompts Story & Task Builder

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