---
title: "Lição 9 - Comandos de barra na CLI do GitHub Copilot"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente ao cloud agent."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como qualquer boa ferramenta de CLI, a CLI do GitHub Copilot inclui vários comandos de barra para interação. Eles exibem funcionalidades avançadas e opções de configuração.

Nesta lição, você vai:

- usar `/context` e `/compact` para gerenciar o contexto da conversa;
- usar `/model` para selecionar modelos;
- usar `/share` para exportar ou compartilhar uma sessão;
- conhecer comandos opcionais para trabalho paralelo, worktrees e delegação ao cloud agent.

## Gerenciar o contexto

Execute `/context` para ver o modelo, o uso de tokens e a divisão do contexto. Depois, execute `/compact` para compactar a conversa e execute `/context` novamente para comparar os resultados.

> [!NOTE]
> A CLI compacta automaticamente o contexto conforme a janela fica cheia. Use `/clear` ou `/new` para começar uma nova conversa ao trocar de tarefa.

## Escolher o modelo

Execute `/model`, explore os modelos disponíveis e mantenha o modelo atual ou selecione outro.

## Compartilhar uma sessão

Entre em `/help` e revise as opções de `/share` disponíveis na sua versão. Você pode exportar uma sessão como Markdown ou HTML, criar um link compartilhável ou publicar um gist.

Revise o conteúdo exportado antes de compartilhá-lo. Sessões podem conter prompts, respostas e detalhes do projeto.

## Opções adicionais

- `/fleet`: divide subtarefas independentes entre subagentes;
- `/worktree`: cria uma worktree Git isolada;
- `/delegate`: envia uma tarefa ao cloud agent, que trabalha de forma assíncrona.

Esses comandos são opcionais e podem criar trabalho adicional. Use uma tarefa nova e bem delimitada e revise os resultados pelo fluxo normal.

## Resumo e próximos passos

Você viu como configurar a CLI, compartilhar sessões e investigar o contexto da conversa. Continue revisando o que aprendeu em [Próximos passos][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
