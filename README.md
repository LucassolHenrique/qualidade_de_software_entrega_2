# Aula 6, 7 e 8 – Planejamento e Execução de Testes Automatizados (Entrega 2)

> **Disciplina:** Qualidade de Software  
> **Projeto:** LocalEats  
> **Integrante:**  
> - Lucas Sol Henrique Jacques de Oliveira (RA: 842100049)

---

# 1. Plano de Testes (Entrega 2)

## 1.1 Objetivo
Validar a integridade técnica do sistema LocalEats através de três níveis de testes automatizados: Unitários (TDD), Funcionais (E2E) e de Comportamento (BDD).

---

## 1.2 Escopo

### O que será testado
- Lógica de cálculo de pedidos (Business Rules).
- Fluxo de login e navegação na interface web.
- Cenários de comportamento do usuário (Gherkin).

### O que NÃO será testado
- Integração real com banco de dados (utilizado mock/simulação).
- Performance e segurança de infraestrutura.

---

## 1.3 Funcionalidades selecionadas
- [Unitário] Cálculo de total, frete e cupons.
- [Funcional] Carregamento da página de login e validação de redirecionamento.
- [BDD] Fluxo completo de entrada do usuário.

---

## 1.4 Estratégia de Testes
- **Tipos de teste:**
  - (X) Funcional (E2E com Playwright)
  - (X) Unitário (TDD com Pytest)
  - (X) BDD (Behavior Driven com Gherkin)

- **Abordagem:**
  Automação completa utilizando Python 3.13, Pytest, Playwright e Pytest-BDD, seguindo o padrão Page Object Model (POM).

---

## 1.5 Responsáveis

| Nome | Responsabilidade |
|------|----------------|
| Lucas Sol | Implementação de lógica, automação e documentação. |

---

# 2. Casos de Teste Automatizados

## CT-01 – Cálculo de Total Simples (Unitário)
**Pré-condição:** Itens no carrinho com preço e quantidade definidos.  
**Resultado esperado:** A soma deve ser exata (preço * quantidade).

## CT-02 – Aplicação de Cupom Percentual (Unitário)
**Pré-condição:** Cupom de 10% ativo.  
**Resultado esperado:** O valor total deve sofrer redução proporcional de 10%.

## CT-03 – Validação de Login Page (Funcional)
**Pré-condição:** Site LocalEats acessível via Vercel.  
**Resultado esperado:** Os campos de E-mail e Senha devem estar visíveis.

## CT-04 – Fluxo de Login Gherkin (BDD)
**Pré-condição:** Usuário na página de login.  
**Passos:** Inserir e-mail, inserir senha e clicar em Entrar.  
**Resultado esperado:** Sistema deve processar a tentativa de redirecionamento.

## CT-05 – Valor Não Negativo (Unitário)
**Pré-condição:** Cupom de valor superior ao total do pedido.  
**Resultado esperado:** O sistema deve retornar 0 e nunca um valor negativo.

---

# 3. Execução dos Testes

| ID     | Resultado (Passou/Falhou) | Evidência |
|--------|--------------------------|--------------------------------|
| CT-01  | Passou                   | Execução via Pytest OK |
| CT-02  | Passou                   | Execução via Pytest OK |
| CT-03  | Passou                   | Playwright Locator detectado |
| CT-04  | Passou                   | Gherkin Steps executados |
| CT-05  | Passou                   | Lógica de max(0, total) OK |

---

# 4. Análise dos Resultados

- **Quantidade de testes executados:** 8
- **Quantidade de testes que passaram:** 8
- **Quantidade de testes que falharam:** 0 (Ambiente simulado estável)

---

# 5. Reflexão

- **O plano de testes ajudou a organizar melhor o processo?** Sim, a separação entre Unitário, Funcional e BDD permitiu cobrir tanto a lógica interna quanto a experiência do usuário de forma isolada.
- **O que o grupo melhoraria no processo de testes?** A inclusão de testes de integração real com a API para validar o fluxo de dados completo.

---

# 6. Conclusão Geral

O sistema LocalEats apresenta uma base técnica sólida para a Entrega 2. As falhas de login (devido à falta de credenciais reais de banco) foram previstas e documentadas via testes de comportamento, enquanto a lógica de negócio foi 100% validada via unitários.

---

## 📂 Estrutura de Arquivos da Entrega
```text
localeats-qa/
├── features/     # Cenários BDD (.feature)
├── pages/        # Page Object Model (POM)
├── src/          # Código Fonte (Lógica de Negócio)
├── tests/        # Scripts de Teste (Pytest)
└── pbl/          # Relatórios individuais de cada aula
```
