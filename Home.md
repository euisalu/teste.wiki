```mermaid
classDiagram
    %% ===== Classes de domínio =====
    class Pacote {
      id
      peso
    }

    class Localidade {
      id
      nome
      facilidades
    }

    class Rota {
      id
      comprimento
    }

    class MeioTransporte {
      id
      cargaMaxima
    }
    class Trem
    class Aviao
    class Caminhao

    class TrechoTransporte {
      id
      ordem
      dataHoraSaida
      dataHoraChegada
    }

    %% ===== Herança (tipos de transporte) =====
    MeioTransporte <|-- Trem
    MeioTransporte <|-- Aviao
    MeioTransporte <|-- Caminhao

    %% ===== Relacionamentos =====
    %% Localidades vizinhas ligadas por Rotas (grafo)
    Localidade "1" -- "0..*" Rota : origem
    Localidade "1" -- "0..*" Rota : destino

    %% Posição atual do pacote
    Pacote "0..*" --> "1" Localidade : posicaoAtual

    %% Pacote é movimentado por vários trechos
    Pacote "1" --> "1..*" TrechoTransporte : compostoPor

    %% Cada trecho vai de uma localidade a outra
    TrechoTransporte "1" --> "1" Localidade : origem
    TrechoTransporte "1" --> "1" Localidade : destino

    %% E usa um meio de transporte específico
    TrechoTransporte "1" --> "1" MeioTransporte : usa
```
