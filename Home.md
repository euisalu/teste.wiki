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
