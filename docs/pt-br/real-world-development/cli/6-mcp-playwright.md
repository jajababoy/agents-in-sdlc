---
title: "Lição 6 - Validar a funcionalidade com Playwright MCP"
description: "Configure o Playwright MCP na CLI do Copilot e use-o para explorar o recurso de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas uma parte do trabalho. Também é necessário lidar com dados, serviços externos e automações disponíveis ao Copilot. É aqui que entram os servidores MCP.

Nesta lição, você vai:

- entender o que é o Model Context Protocol (MCP) e como a CLI do Copilot o usa;
- adicionar o servidor MCP do Playwright, caso ainda não esteja disponível;
- pedir ao agente que controle um navegador e explore o recurso de filtragem.

## O que é o Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real.

Os servidores MCP populares incluem:

- **[Servidor MCP do GitHub][github-mcp]**: fornece acesso a APIs para gerenciar repositórios, issues e pull requests;
- **[Servidor MCP do Playwright][playwright-mcp-server]**: fornece recursos de automação de navegador.

Há muitos outros servidores MCP disponíveis no [registro do MCP][mcp-registry].

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Antes de usá-los, revise o código-fonte, confirme o publicador e considere as implicações de segurança.

## Adicionar o Playwright MCP

1. Retorne ao Codespace.
2. Na CLI do Copilot, execute `/mcp add`.
3. Em name, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo **STDIO** e pressione <kbd>Tab</kbd>.
5. Cole no campo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar.
7. Pressione <kbd>Esc</kbd> para sair.

## Pedir ao Copilot que explore o recurso

Use o seguinte prompt:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

O Copilot iniciará o servidor, interagirá com o site, encerrará o servidor e fornecerá um relatório. Leia o relatório e confirme se tudo se comporta conforme o esperado.

## Resumo e próximos passos

Você usou o servidor MCP do Playwright para explorar o recurso em um navegador real. Em seguida, [crie um agente personalizado de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
