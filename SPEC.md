# SPEC — Exportador de agendamentos do Automation Anywhere 360

## 1. Objetivo e escopo

Gerar localmente um retrato dos agendamentos visíveis à conta autorizada no Control Room. O arquivo lista agendamentos, não o histórico de execuções nem todas as ocorrências futuras de uma série. O programa não roda bots e não altera a agenda.

## 2. Interface e configuração

- Entrada: `python exportar_agendamentos.py --output agendamentos.json`. Saída padrão: `agendamentos.json`. Código de saída zero apenas se o relatório tiver sido escrito; não zero em qualquer falha.
- `python-dotenv` lê `.env` sem sobrepor variáveis já definidas. Três variáveis obrigatórias: `AA_CONTROL_ROOM_URL`, `AA_USERNAME` e `AA_API_KEY`. Validar valores ausentes e a URL HTTPS antes de qualquer requisição. `.env.example` usa somente placeholders.
- Dependências: `requests`, `python-dotenv`; `json`, `argparse`, `pathlib` e módulos auxiliares da biblioteca padrão. Testes com `unittest` e transporte HTTP simulado.

## 3. Fluxo

1. Ler e validar a configuração.
2. Autenticar com `POST /v2/authentication`, enviando `username` e `apiKey`. Validar que a resposta contém token não vazio. Usar o token com `X-Authorization` nas consultas. Impor timeout de conexão e leitura e manter TLS validado.
3. Consultar **Automations Scheduler v2** pela operação de listagem confirmada para a versão instalada. Em versões v34 ou posteriores, a família documentada é `/v2/schedule/automations`. Confirmar método, rota completa, formato retornado, filtros e paginação no Swagger do próprio Control Room em `/swagger/` ou documentação correspondente. Não usar operação de criação, atualização, remoção ou execução. [Documentação oficial](https://docs.automationanywhere.com/r/control-room-apis/cloud-control-room-apis)
4. Se houver paginação, coletar até a condição de fim documentada; detectar página ou cursor repetido e falhar em vez de produzir saída parcial. Deduplicar por ID; se o mesmo ID tiver dados conflitantes, falhar com diagnóstico sanitizado. Usar apenas a lista de campos abaixo.
5. Validar tudo e montar o JSON em UTF-8. Gravar primeiro em arquivo temporário no diretório de destino e substituir o relatório com `os.replace` só depois de concluir a gravação. Limpar temporário em caso de falha. A mensagem de sucesso mostra apenas contagem e destino.

## 4. Contrato do relatório

Exemplo fictício. São nomes **do relatório**, não chaves do payload da API:

```json
{
  "gerado_em": "2026-12-18T14:00:00Z",
  "total": 1,
  "agendamentos": [
    {
      "id": "123",
      "nome": "Conciliação diária",
      "status": "ativo",
      "proxima_execucao": "2026-12-21T11:00:00Z"
    }
  ]
}
```

- `gerado_em`: timestamp UTC ISO 8601 após a coleta; `total`: tamanho exato da lista; `agendamentos`: lista, inclusive vazia em coleta bem-sucedida.
- Cada agendamento tem `id` e `nome` não vazios, `status` derivado dos valores documentados da API, ou `desconhecido` se não identificável, e `proxima_execucao` em UTC ISO 8601 ou `null` se não fornecida. Converter somente se houver fuso ou offset confirmado; não presumir o fuso nem deduzir a próxima execução da recorrência. Ordenar por próxima execução ascendente, nulos ao final, e depois por ID.
- Resposta inválida, erro HTTP, timeout, falta de permissão ou paginação incompleta: encerrar com erro sanitizado e preservar o arquivo anterior. Não gravar uma lista vazia para mascarar uma falha.

## 5. Critérios de aceite

- **CA-01 — Configuração:** cada variável ausente causa falha antes de qualquer chamada; exemplos e logs não contêm segredos.
- **CA-02 — Autenticação:** teste simulado comprova o envio de `username` e `apiKey` no login e do token apenas no cabeçalho da consulta autorizada. Token ausente ou recusa de autenticação encerra o fluxo.
- **CA-03 — Coleta completa:** cenário simulado com duas páginas inclui todos os registros uma vez. Cursor repetido e erro na segunda página não geram relatório parcial.
- **CA-04 — Contrato:** arquivo é JSON UTF-8 válido; contagem, ordem, datas e lista vazia são verificadas. Campo de próxima execução ausente vira `null`, não data inventada.
- **CA-05 — Segurança da escrita:** 401, 403, timeout, JSON inválido e falha de gravação mantêm o arquivo válido anterior e saem com código não zero. Nenhuma chamada de mutação ao Scheduler é efetuada.
- **CA-06 — Evidência:** README registra a origem do contrato e distingue teste simulado de teste real. Sem contrato verificado, marcar a integração real como pendente. A skill explica como executar o fluxo validado sem pedir o valor da chave.
