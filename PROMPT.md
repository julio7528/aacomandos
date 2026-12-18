# Prompt para o Codex: exportar a agenda do Automation Anywhere

Leia `AGENTS.md` e `SPEC.md` na raiz deste projeto. Trabalhe apenas neste repositório e entregue duas coisas:

1. **Exportador em Python.** Implemente a consulta somente de leitura aos agendamentos do Automation 360 e gere `agendamentos.json` no formato da SPEC. Use `requests`, `python-dotenv` e módulos da biblioteca padrão, incluindo `json`. Mantenha o ponto de entrada claro: `python exportar_agendamentos.py --output agendamentos.json`.
2. **Skill de projeto.** Crie uma skill reutilizável chamada `automation-anywhere-schedule-export` em `.agents/skills/automation-anywhere-schedule-export/SKILL.md`. Use frontmatter YAML com `name` e `description`. Na descrição, indique que ela serve para listar, exportar ou verificar agendamentos do Automation 360 em JSON, não para acionar bots. No corpo, explique a configuração, o comando, como validar saída e como diagnosticar falhas sem expor credenciais. A skill deve remeter à SPEC e ao README, sem duplicar o contrato.

## Ordem de execução

1. Inspecione o repositório e releia os critérios de aceite. Preserve o trabalho existente.
2. Confirme o método, a rota, os filtros, a paginação e os campos da operação **de listagem** no Swagger da instância ou em um contrato oficial da mesma versão. Registre a evidência no README. Não adivinhe um path como `/list`. Se não for possível confirmar, implemente as partes independentes e os testes com respostas simuladas; informe o detalhe faltante e deixe a integração real explicitamente pendente.
3. Entregue script, skill, `requirements.txt`, `.env.example`, regras de `.gitignore`, README e testes sem credenciais reais. Não instale a skill globalmente, não envie arquivos a serviços externos e não rode contra produção sem autorização.
4. Rode os testes; use amostras fictícias. Ao terminar, informe arquivos criados, comandos testados, o que ficou sem verificação e como rodar o exportador. Não diga que uma execução real passou se só houve teste simulado.
