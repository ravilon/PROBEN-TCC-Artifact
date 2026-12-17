# MQTT — extrato acadêmico

O coletor utiliza MQTT 5 e QoS 1. O envelope contém identificação da mensagem, instante de origem opcional e conteúdo bruto; o sensor pode ser identificado no contexto da publicação. A confirmação manual segue o resultado da persistência ou tratamento definitivo, e falhas transitórias permitem nova entrega. O serviço preserva o evento no MongoDB antes da transformação canônica. Tópicos, configurações, comandos e credenciais não são publicados.
