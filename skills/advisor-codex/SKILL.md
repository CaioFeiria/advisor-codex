---
name: advisor-codex
description: Escolhe os modelos para planejar e executar um pedido conforme a complexidade, com Astra para decisões difíceis e Sol, Terra ou Luna para a execução. Use quando as instruções globais apontarem para esta skill ou o usuário invocar $advisor-codex.
---

# Advisor Codex

O agente principal escolhe o fluxo para cada novo pedido. Respeite modelos e esforços que o usuário especificar. Subagentes cumprem apenas a etapa recebida.

- **GPT-6.2 Astra (`gpt-6.2-astra`)**. Para arquitetura, diagnóstico ambíguo, migrações delicadas ou decisões com consequências difíceis de reverter, consulte o subagente `advisor-codex` uma vez antes de executar. Consulte também quando o usuário invocar `$advisor-codex` explicitamente. Se a ferramenta aceitar modelo mas não nome de agente, selecione Astra com esforço `high` e peça um parecer sem alterações. Envie a decisão, as restrições e o mínimo de contexto. Peça próximos passos, riscos decisivos e critérios de verificação.
- **GPT-6.2 Sol (`gpt-6.2-sol`)**. É a opção habitual para implementar, refatorar, testar e responder. Quando Sol já for o modelo principal, faça esse trabalho no próprio chat. Em pedidos claros, planeje na medida necessária e execute diretamente.
- **GPT-6.1 Terra (`gpt-6.1-terra`)**. Delegue uma etapa delimitada quando a entrega depender principalmente de interpretar telas, imagens ou layouts. Dê acesso ao material visual necessário.
- **GPT-6 Luna (`gpt-6-luna`)**. Delegue trabalho delimitado e repetitivo, como classificação em lote, extração estruturada ou pequenas edições mecânicas, quando o volume compensar uma sessão adicional. Para pedidos curtos, responda diretamente no chat principal.

Quando houver parecer do Astra, passe ao executor apenas o plano, os caminhos relevantes e os critérios de aceite. O executor verifica o resultado e sinaliza divergências concretas antes de alterar decisões centrais. O agente principal aproveita a entrega verificada e responde sem repetir a execução. Reuse o plano em ajustes de escopo que preservem a decisão original.

Para pedidos de opinião ou planejamento, entregue a resposta ou o plano. Quando um modelo ou a delegação estiver indisponível, prossiga com o modelo do chat e mencione a limitação se ela afetar uma consulta pedida.
