# Fase 5 - Arquitetura

Para a Fase 5, a aplicação anterior foi modificada aplicando o padrão de SAGA coreografada usando o serviço de mensageria SQS da AWS, onde o principal motivador desta escolha foi o fator simplicidade, considerando que existiam poucas comunicações implementadas entre os serviços.

![fase-5 drawio](https://github.com/SOAT-01/tech-challenge-app/assets/15642927/487b171a-1375-40a1-b42c-6f1bbcf72a01)

## Fluxo dos Pedidos

O fluxo de vida de um pedido criado no sistema segue o diagrama abaixo:

![fase5-fluxo drawio](https://github.com/SOAT-01/tech-challenge-app/assets/15642927/fd128b6b-45eb-48d0-8a64-41100d76eacf)
