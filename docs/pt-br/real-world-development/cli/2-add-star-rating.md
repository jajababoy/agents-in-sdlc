---
title: "Lição 2 - Adicionar avaliações por estrelas: uma conquista rápida"
description: "Use a CLI do Copilot para fazer uma pequena alteração nos cartões de jogos, revisá-la em um navegador encaminhado e mesclá-la como sua primeira pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou a CLI do Copilot e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Você solicitará ao agente que mostre essa avaliação, revisará a alteração e a mesclará como sua primeira pull request.

Nesta lição, você vai:

- iniciar uma conversa focada com o Copilot em uma branch de recurso.
- pedir ao agente que faça uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- executar o aplicativo para confirmar a alteração em um navegador encaminhado.
- abrir e mesclar sua primeira pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes do jogo. Porém, os cartões da página inicial mostram apenas o título, a categoria, a editora e a descrição. Como aquecimento, peça ao agente que exiba a avaliação existente em cada cartão — uma alteração pequena e isolada, ideal para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é o lugar em que você trabalha com a CLI do Copilot em uma tarefa. Ao contrário do aplicativo Copilot, uma conversa normal da CLI usa o repositório e a branch Git atualmente ativos no terminal, em vez de criar um worktree dedicado. Conversas salvas permitem retomar a discussão depois, enquanto os arquivos e a branch permanecem como estado Git comum no disco.

Dentro de uma conversa, você verá os prompts e respostas do agente, a atividade das ferramentas enquanto ele explora e edita arquivos e as alterações que pode inspecionar com `/diff`.

## Iniciar uma conversa e solicitar a alteração

1. Retorne ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicie o Copilot com:

   ```bash
   copilot --yolo
   ```

4. Use `/new` e pressione <kbd>Enter</kbd>.
5. Use o seguinte prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisar o diff

Todas as alterações geradas por IA devem ser revisadas antes da mesclagem. Entre em `/diff`, inspecione cada arquivo alterado e confirme que o cartão mostra a avaliação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.

> [!NOTE]
> Como todas as ferramentas de IA generativa são probabilísticas, o código exato pode variar. Revise o comportamento em vez de esperar uma implementação específica.

## Verificar as alterações

Peça ao Copilot que inicie o aplicativo e use o recurso encaminhado pelo Codespaces para revisar a interface atualizada.

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

Quando a porta `4321` estiver disponível, selecione **Open in Browser**, confirme as avaliações e peça ao Copilot que encerre o servidor.

## Abrir e mesclar a primeira pull request

Peça ao agente padrão que confirme a alteração, execute `/pr create`, revise os arquivos e verificações e, quando estiver pronto, selecione **Merge pull request**. Depois, retorne ao Codespace, encerre a CLI do Copilot com `/exit` e atualize `main`:

```bash
git checkout main
git pull
```

## Resumo e próximos passos

Parabéns! Você entregou sua primeira alteração com a CLI do GitHub Copilot. Em seguida, [comece pela issue de filtragem e use os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
