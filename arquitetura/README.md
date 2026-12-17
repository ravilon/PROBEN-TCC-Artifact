# Arquitetura e fluxos

A arquitetura separa aquisição, interpretação, persistência analítica, avaliação e efeitos de gamificação. O coletor preserva eventos brutos no MongoDB e a integração mantém medições canônicas no PostgreSQL. Perfis e versões de interpretação adaptam fontes heterogêneas.

```mermaid
flowchart TD
 S[Fontes heterogêneas] --> T[Coleta MQTT / REST]
 T --> M[(MongoDB: eventos brutos)]
 M --> P[Interpretação por perfil]
 P --> C[(PostgreSQL: medições canônicas)]
 C --> Q[Qualificação por regras]
 C --> A[Agregações]
 C --> E[Avaliação de condições]
 X[Contexto acadêmico e ambiental] --> E
 E --> O[Ocorrências e evidências]
 O --> L[Atividades e ledger de pontos]
 Q --> U[Console de administração]
 A --> U
 L --> U
```

Diagrama lógico produzido para o acervo acadêmico; não representa topologia de rede. A separação entre dados brutos e canônicos preserva o conteúdo original durante o processamento e permite representar parâmetros heterogêneos. O contexto acadêmico associa espaços, pessoas e atividades; o contexto ambiental complementa a avaliação. A qualificação de valores, a avaliação de condições e a concessão de pontos são responsabilidades distintas.

Consulte [modelagem](../modelagem/catalogo.md), [telemetria](../modelagem/mongodb.md), [missões](missoes.md) e [contratos](../documentacao/openapi/contratos.json).
