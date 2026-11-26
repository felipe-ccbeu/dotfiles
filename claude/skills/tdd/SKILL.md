---
name: tdd
description: Fluxo TDD estrito (red → green → refactor). Use quando o usuário pedir TDD ou digitar /tdd.
disable-model-invocation: true
---

# TDD

Siga este fluxo ao implementar a funcionalidade pedida em $ARGUMENTS (ou na conversa).
Regra de ouro: **nunca escreva código de produção sem um teste falhando antes.**

## 0. Preparar
- Descubra o framework de testes e o comando para rodá-los (package.json, pytest.ini, Makefile, etc.). Se não houver, pergunte ao usuário antes de criar um.
- Rode a suíte existente uma vez para saber o estado inicial. Se já houver testes quebrando, avise o usuário.

## 1. Planejar
- Liste os casos de teste: caminho feliz, bordas, entradas inválidas, erros.
- Mostre a lista ao usuário em poucas linhas e ajuste se ele pedir.

## 2. Ciclo (repita para cada caso, um de cada vez)
1. **RED**: escreva UM teste. Rode. Confirme que ele falha **pelo motivo certo** (comportamento ausente, não erro de sintaxe ou import).
2. **GREEN**: escreva o mínimo de código para passar. Rode a suíte inteira.
3. **REFACTOR**: limpe duplicação e nomes, sem mudar comportamento. Rode a suíte de novo.

## 3. Proibido
- Alterar um teste para ele passar. Se o teste estiver errado, explique por quê e peça confirmação.
- Escrever vários testes ou implementar vários casos de uma vez.
- Pular a execução do teste em qualquer etapa.

## 4. Encerrar
Entregue um resumo curto: testes criados, o que foi implementado e o resultado final da suíte.
