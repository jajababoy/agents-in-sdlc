---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o Plan para concordar com uma abordagem, o Autopilot para criar o recurso de filtragem a partir de uma issue e o modo interativo para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um recurso pequeno ao projeto. Alterações maiores exigem um processo mais robusto. A CLI do GitHub Copilot foi criada para funcionar com o fluxo existente de uma organização, garantindo que construamos as coisas certas da maneira correta.

> [!NOTE]
> Você usará a mesma conversa e branch durante o fluxo do recurso. Normalmente seriam usadas branches ou PRs diferentes para tipos diferentes de arquivos, mas faremos um atalho para focar nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub;
- definir os requisitos no modo Plan;
- implementar o recurso no modo Autopilot;
- revisar o código;
- validar o recurso manualmente em um navegador encaminhado.

## Cenário

O catálogo da Tailspin Toys está crescendo e os visitantes precisam filtrar os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como a combinação de categorias precisam ser definidos antes da implementação. Use o modo Plan para decidir esses pontos e autorize uma implementação limitada com o Autopilot.

## Modos de conversa

O **modo de conversa** controla o grau de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de prosseguir.
- **Plan**: o agente cria um plano primeiro e não pode editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Começar pela issue

1. Retorne ao Codespace e confirme que o repositório e o terminal estão prontos.
2. Confirme que a PR da avaliação por estrelas foi mesclada.
3. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicie a CLI do Copilot:

   ```bash
   copilot --yolo
   ```

5. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**, selecione **Allow users to filter games by category and publisher** e pressione <kbd>C</kbd> para adicionar a issue ao prompt.

## Planejar o recurso de filtragem

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan.
2. Adicione este prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Responda às perguntas do Copilot sobre como a filtragem deve funcionar.
4. Expanda o plano com <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux).
5. Revise o plano e peça correções antes de aprová-lo.

## Aprovar o Autopilot

Selecione **Accept plan and build on autopilot (recommended)** ou a opção semelhante da sua instalação. Confirme que o indicador mostra **Autopilot** e acompanhe a geração de código e a execução dos testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro.

## Revisar e verificar a implementação

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive.
2. Execute `/diff` e revise a implementação e os testes.
3. Compare o resultado com a issue e as decisões tomadas no planejamento.
4. Execute as verificações do projeto e peça ao Copilot que corrija quaisquer falhas.

Peça ao Copilot que inicie o aplicativo, abra a porta encaminhada `4321`, teste as combinações de categoria e editora e confirme os estados de redefinição e de resultados vazios.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Em seguida, aprofunde a personalização do código com [instruções personalizadas][next-lesson].

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
