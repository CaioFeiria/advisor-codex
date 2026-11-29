# Advisor Codex

Skill open source que reserva o Astra para decisões difíceis e usa o Sol para executar no dia a dia. O Codex avalia cada pedido e delega somente quando o tipo de trabalho justifica outro modelo.

## Como funciona

1. **Pedido direto.** O chat principal responde ou implementa com o modelo selecionado. O fluxo foi pensado para usar o GPT‑6.2 Sol como padrão.
2. **Decisão difícil.** O subagente `advisor-codex` usa GPT‑6.2 Astra com esforço alto para avaliar arquitetura, diagnosticar problemas ambíguos ou planejar mudanças delicadas. Ele devolve um parecer curto com a recomendação, riscos e critérios de verificação.
3. **Execução.** O Sol implementa e testa seguindo o parecer. Quando a tarefa inclui uma etapa predominantemente visual ou um lote de operações repetitivas, o Codex pode encaminhar essa etapa para Terra ou Luna.

| Modelo | Papel |
| --- | --- |
| GPT‑6.2 Astra | Planejamento de decisões difíceis |
| GPT‑6.2 Sol | Implementação, testes e respostas do dia a dia |
| GPT‑6.1 Terra | Interpretação de telas, imagens e layouts |
| GPT‑6 Luna | Extração, classificação e operações repetitivas em lote |

O principal ganho vem de pular a consulta nos pedidos claros e passar um resumo curto entre modelos. Uma consulta extra pode aumentar o total de tokens e o tempo de resposta. A disponibilidade dos modelos e da delegação depende do cliente, do plano e das configurações do Codex. [Documentação de subagentes](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## Instalação

Use o Codex local com suporte a skills e subagentes. No macOS ou Linux, execute na raiz do repositório clonado:

```sh
codex_home="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$codex_home/skills/advisor-codex" "$codex_home/agents"
cp -i skills/advisor-codex/SKILL.md "$codex_home/skills/advisor-codex/SKILL.md"
cp -i agents/advisor-codex.toml "$codex_home/agents/advisor-codex.toml"
```

Abra uma nova sessão e selecione **GPT‑6.2 Sol** como modelo principal. Para pedir um parecer manualmente, cite `$advisor-codex` na mensagem:

> $advisor-codex avalie como migrar os saves para o novo formato e implemente a opção recomendada.

### Modo automático

Adicione o conteúdo de [`examples/AGENTS.md`](examples/AGENTS.md) às instruções existentes. Use o `AGENTS.md` da raiz de um projeto para ativar só ali ou o `AGENTS.md` do diretório do Codex para ativar globalmente. Se o escopo já tiver um `AGENTS.override.md` ativo, adicione a regra nesse arquivo. Se você personalizou `CODEX_HOME`, ajuste o caminho da skill no exemplo. Abra uma nova sessão para carregar as instruções. [Como o Codex carrega o AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

Para conferir, faça primeiro um pedido direto. Ele deve seguir sem subagente. Depois, peça uma decisão de arquitetura com implementação. A atividade da sessão deve mostrar a consulta antes da execução.

## Licença

[MIT](LICENSE). A licença se aplica à skill, à configuração do subagente e aos exemplos deste repositório. O Codex e os modelos seguem seus próprios termos.
