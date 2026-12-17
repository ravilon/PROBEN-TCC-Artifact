# Metodologia e interpretação

A unidade experimental da comparação entre modos é a repetição (n=3 por modo), não cada mensagem. Cada repetição inclui 60 publicações planejadas. A taxa observada é expressa em mensagens/s. A latência ACK mede a confirmação pelo broker; o atraso canônico mede a diferença entre origem e recebimento da medição canônica, incluindo processamento intermediário. Não são métricas intercambiáveis.

Para uma variável x, a média é soma(x)/n; o desvio padrão amostral é raiz(soma((x−média)²)/(n−1)); o erro padrão é DP/raiz(n). Um intervalo t bilateral de 95% com três repetições usa 4,303 × erro padrão como margem, sob as hipóteses usuais. Os intervalos são exploratórios, dada a amostra reduzida. A média dos p95 das repetições não é o p95 combinado de todas as mensagens.

O CSV preserva a precisão numérica original dos campos selecionados, sem identificadores reais, URLs ou configurações de infraestrutura. A reconciliação permite comparar publicações, medições, valores e avaliações. Pontos são quantidade concedida, não número de lançamentos. A repetição duração 3 permanece incluída, sem exclusão por desempenho ou resultado.

Fonte histórica: commit `57b7c3baed3324d43b4d6eb50be6ec99f2a82781`, relatório results.json da campanha 20261112-04. Não houve nova execução. O CSV não inclui observações por mensagem; não permite recalcular percentis internos de cada repetição.
