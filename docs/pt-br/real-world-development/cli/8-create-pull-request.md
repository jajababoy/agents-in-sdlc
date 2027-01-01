---
title: "Lição 8 - Criar e mesclar a PR do recurso"
description: "Revise o filtragem, as instruções, a skill, o perfil de QA e os testes juntos e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a skill, o perfil de QA e os testes estão na mesma branch. Agora você pode revisá-los juntos e abrir uma pull request.

> [!NOTE]
> Normalmente, o recurso, as instruções, a skill e o agente de QA seriam divididos em várias PRs. Neste workshop, eles permanecem em uma única conversa e branch para simplificar o fluxo.

Nesta lição, você vai:

- conhecer o Agent Merge e como ele automatiza o ciclo de mesclagem;
- revisar a alteração completa e as evidências de validação;
- criar a PR da filtragem;
- habilitar o Agent Merge somente depois da revisão e confirmar a mesclagem.

## Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar uma pull request: corrigir verificações de CI com falha, responder a comentários de revisão e fazer rebase quando necessário. Ele também ativa o auto-merge do GitHub quando o repositório permitir.

Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Gerenciar a PR

1. Retorne ao Codespace.
2. Execute `/agent` e selecione **Default**.
3. Execute `/pr create` para criar a PR.
4. Execute `/pr agentmerge` para ativar o Agent Merge.
5. Aguarde a CI. Quando tudo for aprovado, o Copilot realizará a mesclagem.

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia a razão informada e conclua a mesclagem manualmente quando seu repositório permitir.

## Resumo e próximos passos

Você criou a PR e deixou o Agent Merge cuidar das verificações e da mesclagem após sua revisão. Em seguida, explore [outros comandos de barra da CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
