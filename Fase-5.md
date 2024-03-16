# Fase 5 - Arquitetura

Para a Fase 5, a aplicação anterior foi modificada aplicando o padrão de SAGA coreografada usando o serviço de mensageria SQS da AWS, onde o principal motivador desta escolha foi o fator simplicidade, considerando que existiam poucas comunicações implementadas entre os serviços.

![fase-5 drawio](https://github.com/SOAT-01/tech-challenge-app/assets/15642927/487b171a-1375-40a1-b42c-6f1bbcf72a01)

## Fluxo dos Pedidos

O fluxo de vida de um pedido criado no sistema segue o diagrama abaixo:

![fase5-v2-fluxo drawio](https://github.com/SOAT-01/tech-challenge-app/assets/15642927/03bd5b00-d40b-4657-b07a-530b4f4fbd8d)
