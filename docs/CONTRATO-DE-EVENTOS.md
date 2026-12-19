# Contrato portátil de eventos — DXM 2.0.0

Cada host implementa um adaptador que normaliza sinais para este envelope. Campos opcionais podem ser omitidos; os campos de identidade e execução são obrigatórios.

```json
{
  "schema_version": "1.0",
  "event_id": "evt-uuid",
  "run_id": "run-uuid",
  "sequence": 12,
  "timestamp": "2026-12-19T18:30:00-03:00",
  "agent_id": "agent-gameplay",
  "persona": "Arquiteta de Sistemas de Gameplay",
  "event_type": "agent.progress",
  "phase": "implementation",
  "status": "active",
  "summary": "Implementei a validação do inventário e iniciei os testes.",
  "evidence": [
    {
      "kind": "artifact",
      "ref": "scripts/inventory.gd",
      "sha256": "..."
    },
    {
      "kind": "test",
      "ref": "test_inventory_validation",
      "status": "passed"
    }
  ],
  "impact": "medium",
  "correlation_id": "task-17"
}
```

## Tipos de evento recomendados

`run.started`, `agent.started`, `agent.heartbeat`, `agent.progress`, `agent.phase_changed`, `tool.started`, `tool.completed`, `tool.failed`, `artifact.created`, `artifact.updated`, `checkpoint.created`, `discovery.reported`, `conflict.detected`, `scope.drift_detected`, `blocker.reported`, `agent.completed`, `agent.failed`, `coordinator.decision`, `run.completed`.

## Campos permitidos

IDs, timestamps, números de sequência, ID da tarefa, Persona atribuída, estado, fase, categoria/nome da ferramenta, duração, código de retorno, resumo curto escrito pelo agente, caminho relativo, tipo/hash do artefato, commit, referência externa, resultado de teste, impacto e correlação.

## Campos proibidos

`analysis`, `reasoning`, `chain_of_thought`, `thoughts`, prompt completo, resposta integral, transcript, `tool_input`, `tool_output`, conteúdo bruto de mensagem/arquivo, stdout/stderr integral, cookies, tokens, senhas, API keys e segredos.

O adaptador deve descartar esses campos antes de gravar. Não basta ocultá-los na interface.

## Regras de validação

- `agent_id` deve estar no roster da execução.
- A Persona deve corresponder ao mapeamento atribuído no plano.
- `sequence` deve ser monotônica por execução.
- Eventos duplicados devem ser idempotentes por `event_id`.
- `evidence` deve apontar para recurso verificável; URLs e caminhos não são automaticamente confiáveis.
- `reported` não equivale a `verified`.
- Ações do Maestro são registradas como `coordinator.decision` e nunca são deduzidas apenas do texto livre.

## Tratamento de erro

O adaptador não deve bloquear a tarefa por falha de telemetria (fail-open). Eventos inválidos podem ser descartados e contabilizados como erro de observabilidade, sem serem promovidos ao ledger confiável.
