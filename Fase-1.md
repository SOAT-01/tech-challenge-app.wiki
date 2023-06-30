# Entrega fase 1

## Dicionário de linguagem Ubíqua

* **Cliente** - pessoa que faz o pedido para o atendente
* **Atendente** - pessoa que anota e direciona o pedido do cliente par a cozinha
* **Produto** - item comercializado pela lanchonete, podendo ser classificado pelas categorias.
* **Categoria** - categoria de produto, que pode ser: lanche, acompanhamento, bebida ou sobremesa.
* **Pedido** - contém os produtos que o cliente deseja comprar
* **Cozinha** - local em que os itens do pedido serão preparados
* **Combo** - combinado que o cliente pode comprar composto por Lanche, Acompanhemento, Bebida e Sobremesa.
* **Lanche** - produto normalmente composto por pão, queijo, proteína, vegetais, molhos ou outros ingredientes.
* **Acompanhamento** - produto que geralmente acompanha o lanche e que pode ser consumido anteriormente ou junto com o mesmo, como batata frita, anéis de cebola, nuggets, etc.
* **Bebida** - produto para beber como suco, água, cerveja, refrigerante.
* **Sobremesa** - produto doce, geralmente consumido após o lanche, como tortas, brownies, sundae, etc.
* **Opcional** - itens que podem ser adicionados ou removidos nos produtos adicionados ao pedido, faz parte da personalização. Por exemplo: Bacon extra no lanche, batata com cheddar, bebida sem gelo, lanche sem molho. Podem ter custo ou não.

## Mapeamento de domínios

Domínio: Comercialização de refeições rápidas (lanches, acompanhamentos, bebidas e sobremesas).

Subdomínio | Descrição
---------- | ------
Principal  | Produtos (Lanches, acompanhamento, bebidas e sobremesas). Atendimento ao cliente. Preparo do pedido.
Genérico   | Gestão dos pedidos
Suporte    | Sistema de pagamento/contabilidade

## DDD - Event Storming

Fizemos e organizamos a dinâmica de Event Storming no Miro: https://miro.com/app/board/uXjVMKm6NN0=/

No board é possível verificar que organizamos por fases e definimos também os agregados e contextos delimitados.
