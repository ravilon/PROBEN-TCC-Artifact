# Referência Java — recorte acadêmico

Síntese manual das declarações Java inspecionadas; não é uma exportação integral do JavaDoc nem documentação gerada pela ferramenta javadoc.

## SensorIngestDTOs.CanonicalIngestRequest

Representa uma medição canônica previamente interpretada. Campos selecionados: `messageId` (String), `sensorExternalId` (String), `timestamp` (Instant), `source` (origem), `sourceReceivedAt` (Instant), `values` (Map<String, Object>).

## TelemetryEventDTOs.EventResponse

Representa um evento de telemetria. Campos selecionados: `messageId` (String), `sourceTimestamp` (Instant), `receivedAt` (Instant), `payload` (Object), `expiresAt` (Instant).

Foram omitidos detalhes operacionais, métodos administrativos, autenticação e implementação. Os campos selecionados correspondem aos DTOs inspecionados na versão corrente do código; esta síntese não declara equivalência integral com uma versão histórica.
