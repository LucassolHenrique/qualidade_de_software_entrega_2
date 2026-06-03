# PBL 6: Testes Unitários e TDD (Local Eats)

**Integrante:** Lucas Sol Henrique Jacques de Oliveira (RA: 842100049)

## 🎯 Objetivo
Implementar a lógica de cálculo de pedidos utilizando Test-Driven Development (TDD).

## 📋 Requisitos da Lógica (Business Rules)
1. Calcular a soma total dos itens (preço x quantidade).
2. Aplicar frete ao valor final.
3. Aplicar cupons de desconto (fixo ou percentual).
4. O valor total nunca deve ser negativo.

## 🔄 Metodologia TDD (Red-Green-Refactor)
1. **RED:** Escrita de testes unitários em `tests/test_pbl6_unitario.py` que falharam inicialmente (pois a função não existia).
2. **GREEN:** Implementação da função `calcular_total_pedido` em `src/pedido.py` para fazer os testes passarem.
3. **REFACTOR:** Melhoria do código para garantir legibilidade e tratamento de casos de borda (ex: valores negativos).

## ✅ Resultados
- Foram implementados 5 casos de teste.
- 100% de cobertura da lógica de negócio.
