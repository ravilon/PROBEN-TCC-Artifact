# Experimento histórico dos motores de regras

Extrato do documento de decisão técnica consultado no TCC. JMH 1.37, OpenJDK 21.0.10, Windows 11, 2 forks, 5 aquecimentos e 10 medições de 1 s, com perfil de GC. Hardware não identificado automaticamente; o documento não fixa suficientemente o hash executado. A operação fria inclui compilação da base; a quente reutiliza a base e cria uma sessão por avaliação. O ensaio não inclui rede nem persistência.

| Cenario | Fatos | Threads | Throughput ops/ms | Media ms | p50 ms | p95 ms | p99 ms | KB/op aprox. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Simple instantaneo | 10 | 1 | 1724.164 | 0.001 | 0.001 | 0.001 | 0.002 | 2.4 |
| Simple instantaneo | 100 | 1 | 537.348 | 0.002 | 0.002 | 0.003 | 0.007 | 7.9 |
| Simple instantaneo | 1000 | 1 | 70.222 | 0.016 | 0.011 | 0.026 | 0.049 | 57.1 |
| Drools instantaneo frio | 10 | 1 | 0.023 | 43.200 | 42.009 | 55.325 | 77.956 | 4860.0 |
| Drools instantaneo frio | 100 | 1 | 0.023 | 44.774 | 43.254 | 58.655 | 72.561 | 4966.9 |
| Drools instantaneo frio | 1000 | 1 | 0.022 | 44.619 | 42.500 | 58.907 | 97.750 | 5622.6 |
| Drools instantaneo quente | 10 | 1 | 1.322 | 0.801 | 0.676 | 1.440 | 2.150 | 69.7 |
| Drools instantaneo quente | 100 | 1 | 1.181 | 0.876 | 0.746 | 1.571 | 2.312 | 106.6 |
| Drools instantaneo quente | 1000 | 1 | 0.644 | 1.502 | 1.331 | 2.359 | 3.011 | 459.4 |
| Drools duracao | 100 | 1 | 1.144 | 0.946 | 0.820 | 1.640 | 2.280 | 185.0 |
| Drools duracao | 1000 | 1 | 0.390 | 2.112 | 1.903 | 3.177 | 3.920 | 1203.6 |
| Drools duracao | 5000 | 1 | 0.145 | 6.907 | 6.541 | 9.224 | 11.026 | 4992.6 |

Os números não representam latência de uma missão completa nem capacidade em produção. Não há comparação equivalente do Motor Próprio para duração.
