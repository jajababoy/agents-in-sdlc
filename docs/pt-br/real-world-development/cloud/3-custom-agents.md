---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes especializados em tarefas específicas do fluxo de desenvolvimento. Eles são definidos por arquivos Markdown na pasta `.github/agents` ou globalmente em `~/.copilot/agents`.

## Agentes personalizados e skills

Um agente personalizado é o profissional especializado, enquanto uma skill fornece uma capacidade reutilizável. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as orientações de acessibilidade.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere até encontrar uma configuração adequada ao ambiente.

## Cenário

A Tailspin Toys quer tornar o site acessível a todas as pessoas. Os usuários relataram baixo contraste no tema escuro. A equipe solicitou um modo de alto contraste que possa ser ativado e desativado e que persista no armazenamento local.

## Revisar o agente de acessibilidade

1. Abra `.github/agents/accessibility.md`.
2. Confira os campos `name` e `description` no frontmatter.
3. Revise responsabilidades, práticas recomendadas, exemplos e armadilhas comuns.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios.

## Criar e atribuir uma issue

1. Crie a issue `Add high contrast mode to website`.
2. Defina a descrição como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

3. Selecione **Assign to Copilot**.
4. Selecione o agente **Accessibility** e atribua a tarefa.

Em seguida, monitore e oriente a sessão do agente.

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
