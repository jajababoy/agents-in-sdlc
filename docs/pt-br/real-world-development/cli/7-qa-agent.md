---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a filtragem em um navegador. Agora, reúna esses recursos em um agente personalizado com um processo de QA bem definido.

Nesta lição, você vai:

- entender como um agente personalizado usa instruções, skills e ferramentas MCP;
- criar e revisar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e comparar suas descobertas com a issue de filtragem.

## Criar o perfil de QA

Antes de abrir a PR do recurso, peça ao agente padrão que crie um perfil reutilizável:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Revisar o perfil

Inspecione `.github/agents/qa.agent.md` e confirme que o frontmatter contém uma `description`, que o perfil começa pelos requisitos e que ele usa as instruções do repositório, a skill `quality-checks` e o Playwright MCP. Confirme também que ele informa evidências, solicita aprovação antes de alterar o código de implementação e não confirma alterações nem abre PRs.

## Executar o QA

Retome a conversa de filtragem e ative o agente:

```plaintext
/agent QA
```

Depois, peça:

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

Leia o relatório e confirme se ele está pronto para uma PR.

## Resumo e próximos passos

Você adicionou uma função especialista reutilizável ao fluxo e revisou seu trabalho. Em seguida, [reúna as alterações em uma PR e use o Agent Merge][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
