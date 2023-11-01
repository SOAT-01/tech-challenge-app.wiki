# Arquitetura Geral
Os desenhos abaixo ilustram a visão macro dos fluxos de autenticação (por CPF) e autorização da aplicação.

## Autenticação
![Autenticação](https://i.imgur.com/aiClFKq.png)

Um agente externo (via site web/app) faz a identificação por CPF e a função lambda faz a autenticação se o cliente existe na base. Em caso positivo, gera o token a ser usado nas demais rotas.

## Autorização
![Autorização](https://i.imgur.com/LAU3L8t.png)

O token gerado na autenticação é usado para validar se o agente está autorizado a acessar os demais recursos da aplicação. No desenho acima, os recursos estão protegidos em uma VPC privada, que não é acessada externamente. Entretanto, para fins práticos dessa entrega do Tech Challenge (e também por ser um exercício educacional sem dados sigilosos) preferimos deixar os acessos públicos para facilitar o desenvolvimento de todos do time (caso contrário teríamos que acertar questões de acesso privado, o que não seria o foco desse exercício).