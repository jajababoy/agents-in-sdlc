---
title: "Exercício 1 - Instruções personalizadas (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: Cloud agent →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] permitem informar não apenas o que o Copilot deve fazer, mas também como deve fazê-lo.

Neste exercício, você vai:

- explorar como contexto específico do projeto, padrões de código e documentação chegam ao Copilot;
- adicionar um novo padrão global ao arquivo `.github/copilot-instructions.md`.

## Cenário

A Tailspin Toys possui requisitos de desenvolvimento:

- a camada de dados deve ter testes unitários;
- a interface deve usar tema escuro e uma aparência moderna;
- o código deve incluir comentários TSDoc;
- cada arquivo deve começar com comentários que descrevam sua finalidade.

## Arquivos de instruções

- `.github/copilot-instructions.md` aplica-se a todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md` fornece orientações por linguagem, tipo de arquivo ou tarefa.

> [!NOTE]
> O Copilot Chat, a CLI do Copilot e o cloud agent usam arquivos de instruções do repositório e arquivos com `applyTo`.

## Explorar e atualizar as instruções

1. Abra `.github/copilot-instructions.md`.
2. Revise as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e `.github/instructions/drizzle.instructions.md`.
4. Crie a branch `custom-instructions-cloud`.
5. Adicione abaixo de **Code formatting requirements** as regras para comentários TSDoc e cabeçalhos de arquivo:

   ```markdown
   - New TypeScript files should include a file-level comment header describing the file's purpose.
   - Exported functions should include TSDoc comments.
   ```

## Próximo exercício

Continue para [Exercício 2 - GitHub Copilot cloud agent][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
