# Modelo documental da telemetria

O MongoDB preserva eventos brutos antes da integração canônica. O documento contém identidade do produtor e da mensagem, origem (REST/MQTT), sensor opcional, instante de origem, recebimento, payload, hash do payload, estado, metadados de processamento e reprocessamento e expiração.

```mermaid
flowchart TD
 R[RECEIVED] --> P[PROCESSING]
 P --> A[CANONICAL_ACCEPTED]
 P --> D[CANONICAL_DUPLICATE]
 P --> C[CANONICAL_CONFLICT]
 P --> F[CANONICAL_FAILED]
 P --> X[DISCARDED]
 C --> R
 F --> R
 X --> R
```

O retorno a RECEIVED representa reprocessamento autorizado, não alteração do payload original. A identidade composta por producerId, source e messageId sustenta a restrição de unicidade. Um índice TTL em expiresAt controla retenção dos eventos brutos; a expiração não exclui a medição canônica.

A estrutura processing registra tentativas, contexto de interpretação, resultado e identificação da medição canônica. A estrutura reprocessing e a lista de auditoria registram os pedidos de reprocessamento. A associação com PostgreSQL é lógica, sem chave estrangeira entre bancos.

Exemplo sintético parcial (não é uma mensagem operacional):

```json
{
  "producerId": "produtor-exemplo",
  "source": "MQTT",
  "messageId": "mensagem-exemplo",
  "sensorId": "sensor-exemplo",
  "sourceTimestamp": "2026-01-01T12:00:00Z",
  "receivedAt": "2026-01-01T12:00:01Z",
  "payload": {
    "temperatura": 23.5,
    "presenca": true
  },
  "status": "RECEIVED"
}
```

Fonte: modelo documental histórico, blob `74805b4b6c0d7b109b4f22e58f678cd61504722e`. O exemplo não contém valores reais nem configurações do serviço.
