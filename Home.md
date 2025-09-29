```mermaid
classDiagram
    class Cliente {
      +id
      +nome
      +documento
      +contato
    }

    class Atendente {
      +id
      +nome
      +matricula
    }

    class Marca {
      +id
      +nome
    }

    class Modelo {
      +id
      +nome
    }

    class Veiculo {
      +placa
      +kmAtual
      +anoFabricacao
      +anoModelo
    }

    class Apolice {
      +numero
      +dataEmissao
      +dataVencimento
      +valorTotal
      +situacao
    }

    class Parcela {
      +numero
      +dataEmissao
      +dataVencimento
      +valor
      +dataPagamento
      +valorPago
      +situacao
    }

    class Sinistro {
      +id
      +descricao
      +data
      +local
    }

    class Dano {
      +id
      +descricao
      +valorEstimado
    }

    %% Titularidade e vínculo com veículo
    Cliente "1" --> "0..*" Veiculo : possui
    Cliente "1" --> "0..*" Apolice : titular
    Veiculo "1" --> "0..*" Apolice : segurado

    %% Emissão
    Atendente "1" --> "0..*" Apolice : emite

    %% Pagamento
    Apolice "1" *-- "1..4" Parcela : parcela

    %% Sinistros e danos
    Apolice "1" --> "0..*" Sinistro : gera
    Sinistro "1" --> "0..*" Dano : produz
    Dano "0..*" --> "1" Veiculo : afeta

    %% Modelo/Marca
    Veiculo "*" --> "1" Modelo
    Modelo "*" --> "1" Marca
```




### Diagrama de Domínio – Sistema de Tarefas (v1 – 2025-09-29)

```mermaid
classDiagram
    %% ==== Classes ====
    class Usuario {
      +id
      +nome
      +email
      +senhaHash
      +perfil
    }

    class Tarefa {
      +id
      +nome
      +prioridade: real
      +dataLimite?
      +percentualConcluido: 0..100
      +detalhamento
      +status: {ABERTA, EM_ANDAMENTO, CONCLUIDA}
    }

    class ItemExecucao {
      +id
      +percentual: 0..100
      +descricao
      +dataExecucao?
    }

    %% ==== Relacionamentos ====
    Usuario "1" --> "0..*" Tarefa : cria/éResponsavelPor
    Tarefa "1" *-- "0..*" ItemExecucao : compostaPor

    %% ==== Notas/Regras ====
    note for Tarefa "Quando percentualConcluido == 100% → status = CONCLUIDA (pode ir para lista de concluídas ou ser removida)."
    note for ItemExecucao "Item registra parte do progresso: percentual, descrição e data quando concluído."
```

