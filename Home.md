```mermaid

classDiagram
    class Pedido {
      +numero
      +data
    }

    class ItemDePedido {
      +quantidade
      +precoUnitario
    }

    class Produto {
      +codigo
      +descricao
      +precoLista
    }

    %% Composição: Pedido compõe Itens (1..20)
    Pedido "1" *-- "1..20" ItemDePedido : contém

    %% Associação: cada ItemDePedido refere 1 Produto; um Produto pode estar em vários Itens
    ItemDePedido "1" --> "1" Produto : refere

    %% Notas de regras
    note for Pedido "Um Pedido deve ter entre 1 e 20 itens."
    note for ItemDePedido "Cada Item pertence a 1 Pedido e refere 1 Produto (exatamente)."
```
