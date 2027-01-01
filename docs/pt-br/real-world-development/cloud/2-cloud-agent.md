---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Instruções personalizadas][previous-lesson] |
|:--|

O GitHub Copilot cloud agent pode realizar tarefas em segundo plano. Ao atribuir uma issue, ele cria uma draft pull request, prepara o ambiente e começa a trabalhar.

## Cenários

A Tailspin Toys possui dívidas técnicas e solicitações de recursos. Comece por uma issue que solicita documentação e TSDoc para funções exportadas. Em seguida, atribua uma issue para mostrar jogos relacionados na página de detalhes.

## Escopo das tarefas

Tarefas bem delimitadas produzem melhores resultados. Descreva claramente o problema, os critérios de conclusão e as restrições.

## Revisar as instruções

Antes de atribuir trabalho, revise:

- `.github/copilot-instructions.md`;
- `.github/instructions/unit-tests.instructions.md`;
- `.github/instructions/drizzle.instructions.md`.

Observe como o agente usará padrões de TypeScript, documentação TSDoc e cabeçalhos de arquivo.

## Atribuir uma issue

1. Abra o repositório no GitHub.
2. Selecione a issue **Code lacks documentation**.
3. Selecione **Assign to Copilot**.
4. Acompanhe o progresso da sessão e revise a pull request criada.

## Próximo exercício

Continue para [Exercício 3 - Agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
