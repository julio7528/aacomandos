# Instruções para agentes neste repositório

## Escopo

Mantenha este projeto como exportador local da agenda do Automation Anywhere 360. Leia `SPEC.md` antes de alterar integração, formato ou comportamento de erro. `PROMPT.md` é o ponto de partida da implementação. A skill de projeto fica em `.agents/skills/automation-anywhere-schedule-export/SKILL.md`.

## Limites da integração

- Use HTTPS com validação de certificado. Restrinja autenticação e consulta à origem do Control Room configurado. Não encaminhe credenciais em redirecionamentos; rejeite mudanças de origem.
- Só faça autenticação e consultas de leitura. Nunca crie, edite, exclua ou acione bots ou agendamentos. Não substitua falta de autorização por outro método de acesso. Não adicione execução recorrente, upload ou telemetria sem pedido específico.
- O contrato de listagem deve corresponder à versão da instância. O nome do módulo não comprova a rota, o método, a paginação ou os campos. Não invente parâmetros para um endpoint não verificado.

## Segredos e dados

- Use `AA_CONTROL_ROOM_URL`, `AA_USERNAME` e `AA_API_KEY` no ambiente. Não solicite valores no chat, não os fixe no código e nunca imprima cabeçalhos de autorização, senha, chave, token ou corpos de resposta sensíveis.
- O token é temporário e fica só em memória. Mantenha `.env` e a saída real fora do Git; `.env.example` só pode conter valores fictícios. Respeite a política da empresa para armazenamento e compartilhamento do relatório.
- Use conta com as permissões mínimas necessárias para consultar os agendamentos. Não registre conteúdo de bots, parâmetros de execução, nomes de usuários executores ou credenciais no relatório.

## Verificação e entrega

- Execute os testes locais com HTTP simulado. Uma coleta incompleta não é um relatório válido. Nunca sobrescreva o último JSON válido após falha.
- Preserve arquivos e mudanças do usuário. Teste pelo mesmo ponto de entrada indicado no README. Trabalhe nos bloqueios reversíveis e diga o que não pôde conferir.
- Não confunda testes simulados com acesso real ao Control Room. Para uma validação real, use somente um ambiente e credenciais autorizados, sem expor segredos ou alterar a agenda.
