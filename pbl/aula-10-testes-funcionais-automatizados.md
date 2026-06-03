# PBL 7: Testes Funcionais Automatizados (Local Eats)

**Integrante:** Lucas Sol Henrique Jacques de Oliveira (RA: 842100049)

## 🎯 Objetivo
Automatizar os testes funcionais (E2E) do site Local Eats utilizando Playwright e o padrão Page Object Model (POM).

## 🏗️ Arquitetura (POM)
Para garantir a manutenibilidade, os seletores foram centralizados na classe `LoginPage` em `pages/login_page.py`. Isso separa a "como interagir" da "o que testar".

## 🛠️ Tecnologias
- **Playwright:** Escolhido pela velocidade e suporte nativo a navegadores modernos.
- **Python:** Linguagem base para os scripts de teste.

## 📝 Casos de Teste Automatizados
1. **Login com Sucesso:** Verifica se o usuário consegue preencher os campos e se o sistema tenta o redirecionamento para `index.html`.
2. **Validação de Interface:** Garante que o formulário de login está visível ao acessar a URL.

## ✅ Resultados
- Automação robusta que não quebra facilmente com mudanças simples de UI.
- Uso de `Locators` modernos em vez de seletores frágeis.
