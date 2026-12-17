# Catálogo de dados — recorte acadêmico ampliado

As representações abaixo são extraídas do catálogo técnico consultado. Nomes físicos e identidades estruturais são publicados como elementos do modelo, sem instâncias reais, configurações ou segredos. As identidades listadas não substituem a especificação integral de constraints do DER.

| Banco | Tabela/coleção | Finalidade | Identidade | Classe |
|---|---|---|---|---|
| MongoDB | `raw_telemetry_events` | Evento bruto recebido por REST/MQTT | `producerId + source + messageId` | Bruto |
| PostgreSQL | `medicao` | Medicao canonica por sensor e timestamp | `id` | Canonico |
| PostgreSQL | `parametro_valor` | Valor medido por parametro | `id` | Canonico |
| PostgreSQL | `parametro_def` | Definicao de parametro por tipo de sensor | `id` | Canonico |
| PostgreSQL | `medicao_ingestao_metadata` | Metadata e idempotencia da ingestao canonica | `id`, constraints unicas | Canonico/contexto |
| PostgreSQL | `sensor_integration_profile` | Perfil de integracao | `id` | Configuracao |
| PostgreSQL | `sensor_integration_parser_version` | Versao de parser | `id` | Configuracao |
| PostgreSQL | `sensor_integration_value_mapping` | Mapeamento de valores externos | `id` | Configuracao |
| PostgreSQL | `sensor_integration_binding` | Binding perfil-produtor-sensor/source | `id` | Configuracao |
| PostgreSQL | `sensor` | Sensor fisico/logico | `external_id` | Canonico |
| PostgreSQL | `tipo_de_sensor` | Tipo de sensor | `nome` | Canonico |
| PostgreSQL | `compartimento` | Ambiente fisico | `id` | Canonico |
| PostgreSQL | `analytics_aggregation_job` | Solicitacao de agregacao por periodo | `id`, chave idempotente | Operacional |
| PostgreSQL | `analytics_aggregation_window` | Janela de processamento | `id`, `job_id + window_start` | Operacional |
| PostgreSQL | `analytics_numeric_bucket` | Resultado numerico agregado | `sensor + parametro + inicio + fim + versao` | Analitico |
| PostgreSQL | `grupo_regra` | Grupo de regras de qualidade | `id` | Canonico |
| PostgreSQL | `regra_parametro` | Regra por parametro | `id` | Canonico |
| PostgreSQL | `avaliacao_parametro_valor` | Resultado de avaliacao | `id` | Canonico |
| PostgreSQL | `pessoa`, `pessoa_role` | Usuarios e roles | `id`, role por pessoa | Canonico |
| PostgreSQL | `curso`, `disciplina`, `aluno_disciplina`, `periodo_aula`, `presenca` | Dominio academico | PKs proprias | Canonico |
| PostgreSQL | `missao`, `atividade` | Missoes e atividades, incluindo configuracao e instancia de ciclo | `id`, `pessoa_id + missao_id + chave_ciclo` | Canonico/operacional |
| PostgreSQL | `atividade_evento` | Vinculo idempotente entre atividade e ocorrencia de evento | `atividade_id + evento_ocorrencia_id + tipo` | Operacional |
| PostgreSQL | `pontos_lancamento` | Ledger append-only de pontos | `id`, `chave_idempotencia`, uma concessao automatica por atividade | Auditoria |
| PostgreSQL | `evento_definicao`, `evento_condicao` | Catalogo de eventos configuraveis de missoes | `id`, condicao por `evento_definicao_id + ordem` | Configuracao |
| PostgreSQL | `evento_ocorrencia`, `evento_ocorrencia_evidencia`, `evento_avaliacao_request` | Persistencia operacional do motor de eventos | `id`, `chave_idempotencia`, uma request por `medicao_id` | Operacional |
| PostgreSQL | `evento_janela_avaliacao`, `evento_janela_evidencia` | Janelas temporais persistentes de missoes | `id`, `chave_idempotencia` | Operacional |
| PostgreSQL | `contexto_compartilhado` | Contexto compartilhado para ambientes e consultas externas | `id` | Configuracao |
| PostgreSQL | `contexto_integracao_externa` | Configuracao de fonte HTTP para observacoes externas | `id`, sensor/contexto | Configuracao/segredo cifrado |
| PostgreSQL | `contexto_coleta_execucao` | Auditoria de testes e execucoes de coleta | `id`, integracao/data | Operacional/auditoria |
| PostgreSQL | `regra_ambiente`, `regra_ambiente_execucao` | Regras ambientais e historico do worker | `id`, escopo e chave de idempotencia da execucao | Configuracao/operacional |

## Invariantes e relações

- A medição canônica e os valores parametrizados são persistidos no PostgreSQL; valores numéricos, booleanos e textuais são representados separadamente. A retenção TTL aplica-se à telemetria bruta, não às medições canônicas.
- A versão de interpretação e o vínculo de integração permitem selecionar o perfil de uma fonte sem ambiguidade.
- O bucket numérico é identificado por sensor, parâmetro, intervalo e versão; jobs e janelas representam o processamento das agregações.
- O vínculo acadêmico do aluno com a disciplina é qualificado pelo período letivo; o registro de período de aula não contém esse atributo.
- A identidade de uma atividade combina pessoa, missão e ciclo. O progresso necessário e a conclusão automática são copiados da configuração da missão na criação da atividade.
- O vínculo atividade-evento evita progresso duplicado. O ledger append-only calcula saldo pela soma dos lançamentos, sem armazená-lo na entidade pessoa.
- Ocorrências preservam snapshots JSONB e evidências; transições distinguem os papéis ANTES e DEPOIS. Janelas temporais persistem evidências por medição e parâmetro.
- O catálogo consultado distingue beneficiários vinculados à disciplina de presença confirmada; não se deve inferir identificação individual por sensor.

[DER integral](DER-PROBEN.drawio) · [Modelo documental](mongodb.md)

Fonte: catálogo técnico, blob `a686ae4b59f5bf8fcdabe59ac87b2cc06900282b`. Trata-se de recorte, não exportação de dados ou DDL.
