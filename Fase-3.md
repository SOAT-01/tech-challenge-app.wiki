# Arquitetura
Os desenhos abaixo ilustram a visão macro dos fluxos de autenticação (por CPF) e autorização da aplicação.

## Autenticação
![Autenticação](https://i.imgur.com/2lmjmIi.png)

Um agente externo (via site web/app) faz a identificação por CPF e a função lambda faz a autenticação se o cliente existe na base. Em caso positivo, gera o token a ser usado nas demais rotas.

## Autorização
![Autorização](https://i.imgur.com/LAU3L8t.png)

O token gerado na autenticação é usado para validar se o agente está autorizado a acessar os demais recursos da aplicação. No desenho acima, os recursos estão protegidos em uma VPC privada, que não é acessada externamente. Entretanto, para fins práticos dessa entrega do Tech Challenge (e também por ser um exercício educacional sem dados sigilosos) preferimos deixar os acessos públicos para facilitar o desenvolvimento de todos do time (caso contrário teríamos que acertar questões de acesso privado, o que não seria o foco desse exercício).

## Cluster EKS
A arquitetura do cluster EKS é a mesma descrita na [Fase 2](https://github.com/SOAT-01/tech-challenge-app/wiki/Fase-2), a diferença está na parte do banco de dados, que foi "quebrada" em duas bases diferentes: O MongoDB (Atlas) se manteve para os pedidos, e um banco PostgreSQL (RDS) foi incluído para fazer a gestão de produtos e clientes ([justificativa aqui](https://github.com/SOAT-01#minidisc-justificativa-e-modelagem-dos-bancos-de-dados)).

![Arquitetura Kubernetes](https://i.imgur.com/beqs6FJ.png)


