# PROBEN — resumo histórico de Smoke Tests

Extrato sanitizado do relatório histórico de 17 de setembro de 2026. Não representa nova execução.

| Indicador | Resultado registrado |
|---|---:|
| Verificações aprovadas | 112 |
| Avisos | 5 |
| Falhas | 0 |
| Duração total (s) | 71,6 |

O relatório original registrou status PASSED. O extrato omite rotas, endereço do ambiente, identificadores e mensagens internas. Os resultados não demonstram ausência de defeitos nem certificam segurança.

## Cobertura funcional observada

| Domínio | Verificações registradas |
|---|---|
| Contexto acadêmico | Sincronização de horários e retorno de identificação de tarefa; conclusão não comprovada nessa execução |
| Sensores e parâmetros | Cadastro, ocultação lógica, consulta e restauração |
| Missões | Criação, alteração, seleção por estado e desativação lógica |
| Atividades | Atribuição, prevenção de duplicidade, progresso, conclusão, expiração e resumo |
| Regras | Alteração, desativação e reativação |
| Medições | Ingestão sintética e recuperação por sensor e ambiente |
| Presença | Registro de entrada e saída e consulta de ocupação |

## Cinco avisos registrados

| Aviso | Interpretação limitada ao relatório |
|---|---|
| Sincronização de ambientes interrompida | A operação não terminou dentro da execução registrada |
| Consulta de estado da sincronização acadêmica não concluída | Não foi possível verificar o estado |
| Verificação de persistência da tarefa omitida | Dependia da consulta anterior |
| Criação de usuário de teste com conflito | Identidade de teste já existente |
| Limpeza de presença anterior sem sessão aberta | Não havia sessão a encerrar |

Os avisos não foram reclassificados como sucesso. O total de 112 aprovações é o contador do relatório, não uma contagem independente de testes unitários. Esta síntese não inclui rotas, identidades, detalhes de autorização, mensagens de erro ou configurações reais.

Fonte: relatório histórico, blob `4337d992d83975df76ee0c6f5b7ab61fc0449694`.
