# Missões e semântica temporal

A avaliação instantânea compara os fatos disponíveis com as condições configuradas. A avaliação por duração verifica a manutenção da condição durante um período; não equivale a uma verificação pontual no encerramento. O disparo por transição considera a mudança de estado. A avaliação de condições é separada dos efeitos persistentes sobre atividades e pontos.

## Janela encerrada

Uma medição que satisfaz as condições obrigatórias abre uma janela persistida. Seu intervalo é semiaberto [início, fim), com fim igual ao início mais a duração configurada. Medições posteriores do mesmo contexto registram evidências; uma condição falsa intermediária não invalida automaticamente a janela. Lacunas além do limite de amostragem podem expirá-la.

No fechamento, os fatos persistidos no PostgreSQL são reconstruídos para o intervalo e o último fato de cada parâmetro requerido é avaliado. ALL exige todos os parâmetros obrigatórios satisfeitos; ANY exige pelo menos um. Condições opcionais podem compor a evidência, mas não decidem a ocorrência. A confirmação utiliza identidade idempotente da ocorrência e preserva evidências dos fatos considerados. Aplicação de atividades e pontos depende da habilitação do processamento correspondente.

A documentação consultada limita JANELA_ENCERRADA ao modo INSTANTANEO. Não se afirma suporte equivalente para duração, agregação ou contagem.

Fonte: documento técnico MissionEventWindowClosedSemantics.md, blob `8b39013892e9a0d4d4f001555071593371e964e5`.
