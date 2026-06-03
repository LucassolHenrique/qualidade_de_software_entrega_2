# PBL 8: BDD e Automação Orientada a Comportamento (Local Eats)

**Integrante:** Lucas Sol Henrique Jacques de Oliveira (RA: 842100049)

## 🎯 Objetivo
Aplicar o Behavior Driven Development (BDD) para alinhar a visão técnica com a visão de negócio.

## 🗣️ Linguagem Onipresente (Gherkin)
Utilizamos a sintaxe `Given/When/Then` para descrever as funcionalidades no arquivo `features/busca_restaurantes.feature`.
- **Given (Dado que):** Contexto inicial (página de login).
- **When (Quando):** Ação do usuário (inserir credenciais).
- **Then (Então):** Resultado esperado (redirecionamento).

## 🤖 Automação com Pytest-BDD
A implementação técnica em `tests/test_pbl8_bdd.py` consome o arquivo `.feature` e executa os passos utilizando as mesmas classes POM do PBL 7, promovendo o reuso de código.

## ✅ Resultados
- Documentação viva: o requisito é o próprio teste.
- Facilidade de leitura para membros não técnicos da equipe.
