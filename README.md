# DXM Protocol — Versão estendida

**DXM 2.0.0 · Lei da Harmonia**

O DXM (Deux Ex Machina) é um protocolo de orquestração multiagente e coordenação por Personas. Esta edição acrescenta uma camada de observabilidade para que cada especialista acompanhe o próprio trabalho e comunique ao Maestro sinais verificáveis de progresso, descoberta, risco, conflito e desvio de escopo.

## O que esta edição acrescenta

- **Arsenal:** inventário passivo de capacidades e transportes disponíveis no host.
- **Expression of Thought:** planejamento de tarefas e atribuição de Personas exclusivas aos agentes.
- **Harmony / Lei da Harmonia:** fluxo de eventos por agente, validação de identidade, checkpoints, evidências, detecção de divergências e recomendações para o Maestro.
- **Metatron:** visão consolidada do projeto, síntese de descobertas e propostas de coordenação.
- **Adaptadores de host:** contrato comum para hooks nativos, subagentes, MCP, A2A, APIs e execução local.

## Lei da Harmonia

O Maestro não deve receber nem armazenar raciocínio privado oculto. O DXM observa apenas sinais fornecidos explicitamente pelo host: ciclo de vida de agentes, progresso, chamadas de ferramentas (metadados permitidos), checkpoints, arquivos/artefatos referenciados, resultados de testes e relatórios estruturados escritos pelo próprio agente.

Uma hipótese promissora pode recomendar **ADAPT**; um conflito entre especialidades ou desvio de escopo pode recomendar **ALTER**; falta de evidência gera **HOLD**. Toda decisão é consultiva e exige revisão do Maestro/Criador. Nenhum agente altera silenciosamente o trabalho dos demais.

## Conteúdo deste repositório

- `docs/LEI-DA-HARMONIA.md`: arquitetura e regras de coordenação.
- `docs/CONTRATO-DE-EVENTOS.md`: contrato portátil de eventos e payloads permitidos.
- `research/OPEN-SOURCE-RESEARCH.md`: referências técnicas e decisões de projeto.
- `RELEASE-2.0.0.md`: escopo, limitações e validação da versão.

O pacote integral executável DXM 2.0.0 está disponível como artefato ZIP nesta conversa. Este repositório foi preenchido com a especificação e os contratos públicos; **não** é um espelho integral de todos os arquivos Python do ZIP.

## Limite importante

Hooks são específicos de cada host. A integração automática incluída nesta edição é para Claude Code quando seus hooks são instalados. Outros hosts precisam de um adaptador compatível ou podem emitir eventos pelo CLI. Isso não concede acesso universal a contas abertas no navegador e não revela chain-of-thought privado.

## Segurança e governança

- Não coletar prompts, raciocínio privado, transcript, conteúdo bruto de ferramentas ou credenciais.
- Preferir IDs, timestamps, estados, nomes de ferramentas permitidos, referências de artefatos e hashes.
- Tratar relatórios dos agentes como declarações, não como fatos.
- Exigir evidência verificável para descobertas e mudanças arquiteturais.
- Uma pessoa/agente escritor por checkout/arquivo; revisores podem operar em leitura ou worktrees separadas.
- Adaptar/alterar significa propor e coordenar mudanças, nunca sobrescrever sem autorização.

Consulte os documentos em `docs/` e `research/` para o contrato completo.
