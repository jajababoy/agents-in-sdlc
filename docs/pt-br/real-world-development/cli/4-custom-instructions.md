---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa deve ser executada de uma maneira específica, essa orientação deve estar disponível para o Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas o código desejado, mas também como ele deve ser estruturado.

Nesta lição, você vai:

- explorar como instruções do repositório e instruções com escopo de caminho chegam ao agente;
- atualizar o arquivo de instruções para garantir a adoção dos padrões de código;
- observar o impacto dos arquivos de instruções no código.

## Cenário

Como em qualquer boa equipe de desenvolvimento, a Tailspin Toys possui práticas e requisitos. Entre eles:

- comentários devem explicar a intenção e decisões não óbvias, em vez de repetir o código;
- funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores de retorno com TSDoc/JSDoc, incluindo um argumento `db` injetável quando existir;
- componentes reutilizáveis do Astro devem documentar os contratos de suas `Props`;
- a orientação existente de formatação e lint deve ser preservada.

## Arquivos de instruções

Há dois tipos de arquivos de instrução:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, que fornece orientações específicas para linguagens, tipos de arquivo ou tarefas.

> [!NOTE]
> Outros formatos e níveis de suporte variam conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explorar os arquivos deste projeto

1. Retorne ao Codespace e abra `.github/copilot-instructions.md`.
2. Leia a descrição do projeto e as orientações de código.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e consulte os links para outros arquivos e exemplos.

## Atualizar as instruções

Localize a seção **Code formatting guidance** em `.github/copilot-instructions.md` e adicione como último item:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

## Usar a orientação atualizada

1. Saia da conversa com `/exit`.
2. Na branch `game-filters-cli`, execute `copilot --resume`.
3. Se solicitado, selecione a conversa de filtragem e confirme a branch.
4. Peça ao Copilot que atualize o código gerado conforme a nova orientação.
5. Execute `/diff` e revise os comentários TSDoc adicionados aos arquivos TypeScript.

## Resumo e próximos passos

Você viu como a CLI do Copilot usa arquivos de instruções e aplicou um novo padrão ao recurso. Em seguida, [personalize e execute a skill reutilizável quality-checks][next-lesson].

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
