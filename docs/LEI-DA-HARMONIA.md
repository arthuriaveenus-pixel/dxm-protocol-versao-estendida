# Lei da Harmonia — DXM 2.0.0

## 1. Objetivo

A Lei da Harmonia transforma o conjunto de agentes especializados em uma equipe observável e coordenável. Cada agente trabalha sob uma Persona focal, em uma tarefa delimitada, e transmite eventos estruturados ao Maestro. O Maestro acompanha o estado do projeto, identifica dependências, compara trajetórias e recomenda quando preservar, adaptar ou alterar o plano.

“Uma mente” significa uma visão operacional unificada, não consciência compartilhada nem acesso irrestrito ao estado mental interno dos modelos.

## 2. Fontes de sinal

O protocolo usa somente dados expostos pelo host ou declarados em contratos:

1. **Ciclo de vida:** agente iniciado, encerrado, falhou, transferiu a tarefa.
2. **Progresso:** fase, percentual opcional, próximo passo e bloqueio.
3. **Ferramentas:** nome/categoria, estado, duração e resultado resumido sem corpo bruto.
4. **Artefatos:** caminho relativo, tipo, hash, commit, referência de diff, teste associado.
5. **Checkpoint:** decisão registrada e estado de trabalho seguro para retomar.
6. **Descoberta:** hipótese, impacto esperado, referências verificáveis, confiança declarada.
7. **Conflito:** incompatibilidade com requisito, interface, arquitetura, dependência ou resultado de outra Persona.
8. **Desvio de escopo:** trabalho que excede a tarefa ou contradiz o plano acordado.
9. **Relatório:** resumo curto escrito pelo agente, com o que foi feito, o que falta e quais evidências sustentam as afirmações.

A interface pode exibir análise ao usuário em algumas plataformas. O DXM não presume que essa análise seja completa, exportável ou equivalente ao raciocínio interno. Se o host não disponibilizar esse conteúdo, o agente ainda reporta progresso e evidências estruturadas. O protocolo nunca tenta reconstruir raciocínio oculto a partir de logs parciais.

## 3. Pipeline de Harmonia

1. **Registrar execução:** o Maestro cria um `run_id`, define objetivo, plano, agentes e Personas.
2. **Fixar identidade:** cada evento deve corresponder a um `agent_id` e à Persona atribuída no roster.
3. **Receber sinais:** o adaptador converte eventos do host para o contrato DXM.
4. **Sanitizar:** payloads são reduzidos a uma allowlist. Campos de raciocínio, prompt, transcript, conteúdo de ferramentas e credenciais são descartados.
5. **Analisar por Persona:** a Persona responsável verifica relevância para sua especialidade, dependências, aderência à tarefa e qualidade das evidências.
6. **Atualizar o Maestro:** os sinais são agregados em uma linha do tempo do projeto, por agente, área, risco e dependência.
7. **Recomendar ação:** o motor emite CONTINUE, ADAPT, ALTER ou HOLD, com razões e evidências.
8. **Revisar e registrar decisão:** o Maestro/Criador aprova, rejeita ou solicita nova análise; a decisão entra no ledger encadeado por hash.

## 4. Semântica das decisões

| Ação | Quando sugerir | O que significa |
|---|---|---|
| CONTINUE | Trabalho coerente e sem risco novo | Manter plano e fronteiras atuais. |
| ADAPT | Descoberta relevante, compatível e sustentada por evidência | Propor melhoria localizada, atualizar dependências e replanejar tarefas afetadas. |
| ALTER | Conflito material, incompatibilidade ou desvio importante | Pausar a parte afetada e propor alteração de direção ou contrato. |
| HOLD | Evidência insuficiente, identidades inconsistentes ou risco não resolvido | Não avançar a decisão até revisar os dados. |

Um evento de descoberta isolado não autoriza uma alteração. O Maestro compara impacto, custo, risco, dependências e consistência com os objetivos. Uma recomendação pode ser rejeitada sem penalizar o agente que reportou a descoberta.

## 5. Provas e confiabilidade

Relatórios são autocomentários do agente, não provas independentes. Quando possível, uma afirmação deve incluir um ou mais destes itens:

- caminho relativo e hash SHA-256 de um artefato;
- commit e referência de diff;
- ID e resultado de teste;
- URL/referência de documentação ou issue;
- checkpoint reproduzível;
- comparação observável antes/depois.

O Maestro distingue `reported`, `observed` e `verified`. Um resultado só recebe `verified` após checagem externa do artefato ou execução de validação apropriada.

O ledger usa sequência e encadeamento de hashes para revelar alteração ou remoção posterior de eventos. Hash não prova que o conteúdo original era verdadeiro; ele protege a integridade da trilha.

## 6. Lei de propriedade do trabalho

- Uma Persona focal por agente e uma responsabilidade primária por tarefa.
- Um único escritor por arquivo/checkout compartilhado.
- Revisores operam em modo somente leitura ou em branches/worktrees separadas.
- Mudanças de escopo, Persona ou dependências são explicitamente propostas.
- O Maestro mantém o mapa de dependências e comunica impactos cruzados.
- Nenhuma ação `ADAPT` ou `ALTER` modifica código ou prompts sem aprovação.

## 7. Privacidade e limites

Nunca persistir: chain-of-thought, análise privada, prompt completo, transcrição, corpo bruto de mensagens, conteúdo de ferramentas, stdout/stderr integral, tokens de acesso, senhas, cookies ou segredos.

O adaptador deve falhar de forma aberta: se observabilidade falhar, não deve impedir que o agente execute a tarefa, a menos que o host ou o operador configure explicitamente uma política de bloqueio independente.

## 8. Portabilidade

O contrato DXM é independente de fornecedor. Adaptadores podem mapear hooks do Claude Code, streams e checkpoints do LangGraph, spans do OpenTelemetry, tracing do OpenAI Agents SDK, eventos MCP/A2A ou relatórios manuais via CLI. A disponibilidade real depende do host, das permissões e do transporte instalados.

A edição 2.0.0 inclui integração automática de hooks Claude Code. Para outros hosts, é necessária implementação do adaptador ou emissão explícita de eventos com o comando `harmony record`.

## 9. Fluxo operacional sugerido

- Antes da execução: inventariar capacidades do host, validar roster e escrever o plano.
- Durante a execução: emitir heartbeat em mudanças significativas; reportar progresso, bloqueios e artefatos.
- Em decisões relevantes: registrar discovery/conflict/scope_drift com evidências.
- Após conclusão: validar artefatos e testes, sintetizar por Persona e fechar execução.
- Antes de alterações: revisar impacto cruzado, obter aprovação e gerar novo checkpoint.

## 10. Resultado esperado

O Maestro consegue responder: quem está fazendo o quê; em que fase está cada especialidade; quais arquivos e testes foram afetados; qual descoberta pode melhorar o plano; onde há conflito ou desvio; que evidências existem; e qual decisão humana é necessária.
