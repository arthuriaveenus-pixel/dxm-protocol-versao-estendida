# DXM Protocol — Release 2.0.0

- **Codinome:** Lei da Harmonia
- **Data:** 19 de dezembro de 2026
- **Base:** DXM 1.9.0
- **Pacote de distribuição:** `dxm-protocol-versao-estendida-2.0.0.zip`
- **SHA-256 do ZIP:** `56faa31859427cb1b560d51418a3685573eb2e5a9671d8352484cc92060bd900`
- **Patch unificado da atualização:** `DXM-2.0.0.patch`
- **SHA-256 do patch:** `048f52fa637b33e98b55ab8f32b7beab57921d94be8c3f9fc49c27fdde25e4e8`

## Validação realizada

- Verificação estática: 57 arquivos Python, 26 JSON, 7 subagentes e 114 caminhos referenciados.
- Suíte automatizada: 216 testes aprovados em 13 módulos (executados módulo a módulo).
- Teste de integração: eventos de duas Personas, descoberta com evidência, recomendação ADAPT, exigência de revisão do coordenador e integridade SHA-256 do ledger.
- Verificação do patch: aplicado sobre a base DXM 1.9.0 e passou no validador estático da versão 2.0.0.

## Limitações conhecidas

- Hooks automáticos incluídos nesta release para Claude Code; outros hosts precisam de adaptador explícito ou eventos manuais via CLI.
- Não houve conexão nem teste real com sete contas IA autenticadas no navegador.
- Não existe captura ou armazenamento de raciocínio privado.
- ADAPT/ALTER são recomendações revisáveis; não há mutação automática.
- O repositório contém a especificação pública da extensão. O ZIP integral da implementação foi entregue como artefato separado nesta conversa; os arquivos Python integrais não foram espelhados individualmente neste repositório.
- Nenhuma licença foi adicionada. O repositório é público, mas a licença open-source deverá ser escolhida pelo mantenedor antes de declarar permissões explícitas de reutilização.
