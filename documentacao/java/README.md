# Referência Java — recorte acadêmico

Síntese manual baseada nas declarações Java inspecionadas, não JavaDoc gerado. Os nomes abaixo identificam tipos e campos de domínio, não operações de rede.

| Tipo | Campos selecionados e tipos Java |
|---|---|
| SensorIngestDTOs.CanonicalIngestRequest | messageId, sensorExternalId: String; timestamp, sourceReceivedAt: Instant; source: enum de origem; values: Map<String,Object> |
| SensorIngestDTOs.CanonicalIngestResponse | status, messageId: String; duplicate: boolean; medicaoId: UUID; apiReceivedAt, originalApiReceivedAt, duplicateDetectedAt, conflictDetectedAt: Instant |
| TelemetryEventDTOs.EventResponse | id, producerId, messageId, sensorId, payloadHash: String; source e status: enums; sourceTimestamp, receivedAt, expiresAt: Instant; payload: Object |
| MedicaoDTOs.MedicaoResponse | id: UUID; sensorExternalId, tipoNome, compartimentoId, source: String; timestamp, receivedAt: Instant; valores: Map<String,Object>; qualificacoes: Map<String,List<ParametroQualificacaoResponse>> |
| MedicaoDTOs.ParametroQualificacaoResponse | id, regraParametroId: UUID; regraNome, mensagem: String; resultado: enum; severidade: int; avaliadoEm: Instant |
| NumericBucketDTOs.NumericBucketResponse | sensorExternalId, sensorNome, parametroNome, unidade, compartimentoId: String; parametroDefId: UUID; bucketStart, bucketEnd: Instant; averageValue, minimumValue, maximumValue: BigDecimal; sampleCount: long; aggregationVersion: int |

Na ingestão, messageId e sensorExternalId não podem ser vazios; timestamp e source são obrigatórios; values não pode ser vazio. A resposta distingue criação, duplicidade e conflito. A medição expõe valores indexados pelo nome do parâmetro e suas qualificações. O bucket representa estatísticas por intervalo e versão de agregação.

[Contratos OpenAPI estáticos](../openapi/contratos.json). Não há garantia de equivalência integral com a versão histórica implantada. Estruturas administrativas e detalhes operacionais não foram incluídos.
