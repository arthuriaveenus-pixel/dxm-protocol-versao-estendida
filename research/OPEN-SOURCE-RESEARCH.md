# Pesquisa open source — observabilidade multiagente e Lei da Harmonia

**Verificada em:** 19 de dezembro de 2026.

Esta pesquisa informa a arquitetura do DXM 2.0.0. As referências são projetos upstream e documentação técnica; o DXM não copia código nem presume que uma API de um projeto seja compatível automaticamente com outro.

## Referências e decisões

### Claude Code hooks
https://docs.anthropic.com/en/docs/claude-code/hooks

A documentação apresenta eventos de ciclo de vida e ferramentas que permitem integrar ações a momentos do fluxo do Claude Code. O DXM usa hooks para converter eventos observáveis em sinais normalizados e manter a integração fail-open. Campos de texto bruto não são persistidos.

### LangGraph — streaming e checkpoints
https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/types.py

O LangGraph documenta modos de stream para updates, custom events, mensagens, checkpoints e eventos de tarefas. O DXM adota a ideia de evento tipado, progresso granular e checkpoint, sem exigir LangGraph como dependência.

### OpenAI Agents SDK — tracing
https://github.com/openai/openai-agents-python
https://openai.github.io/openai-agents-python/tracing/

O SDK fornece tracing para execuções de agentes, gerações de modelo, ferramentas, handoffs e guardrails. O DXM mapeia esses conceitos para seu envelope genérico quando um adaptador do host está disponível.

### OpenTelemetry — GenAI semantic conventions
https://github.com/open-telemetry/semantic-conventions-genai
https://opentelemetry.io/docs/specs/semconv/gen-ai/

As convenções definem atributos e spans para operações de IA generativa, incluindo invocação de agentes e execução de ferramentas. O DXM usa esses padrões como inspiração de nomes e correlação de spans; esta versão ainda não oferece exportador OTLP nativo.

### Model Context Protocol (MCP)
https://modelcontextprotocol.io/specification/

O MCP descreve interoperabilidade entre aplicações e servidores de ferramentas. No DXM, MCP pode ser um transporte de capacidades e ferramentas; não é por si só um registro universal de progresso de todos os agentes.

### Agent2Agent (A2A)
https://a2a-protocol.org/latest/

A2A fornece padrões para descoberta e comunicação entre agentes. O DXM mantém seu próprio roster/ledger e pode mapear mensagens A2A por adaptador, sem presumir que a plataforma esteja habilitada.

## Síntese comparativa

| Projeto | Conceito aproveitado | Limite na integração DXM |
|---|---|---|
| Claude Code | Hooks de ciclo de vida, subagentes e ferramentas | Eventos dependem de instalação e da versão do host. |
| LangGraph | Streams, tarefas e checkpoints | Somente disponível quando o host usa LangGraph ou expõe formato equivalente. |
| OpenAI Agents SDK | Tracing de agente, ferramenta e handoff | Não dá acesso aos outros hosts ou às contas do navegador. |
| OpenTelemetry | Contexto, spans e semântica | DXM 2.0.0 ainda não exporta OTLP nativamente. |
| MCP | Descoberta e chamada de ferramentas | Não substitui o protocolo de coordenação nem a decisão do Maestro. |
| A2A | Descoberta e mensagens entre agentes | Exige adaptador/endpoint A2A configurado. |

## Conclusões de projeto

1. Nenhum sistema deve pressupor acesso ao chain-of-thought privado.
2. Um fluxo de eventos tipado é mais portátil do que raspar painéis ou interpretar logs arbitrários.
3. A linha do tempo precisa distinguir declaração do agente, observação do host e verificação externa.
4. O Maestro recomenda CONTINUE, ADAPT, ALTER ou HOLD, mas não deve alterar o projeto silenciosamente.
5. A integridade do ledger protege a trilha contra alterações posteriores; não garante a verdade dos eventos.
6. O transporte e a cobertura variam por host; portabilidade exige adaptadores explícitos.
