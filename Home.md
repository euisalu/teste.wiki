```mermaid
classDiagram
    class Usuario {
      +login
      +senha
    }

    class Tarefa {
      +nome
      +prioridade: real
      +dataLimite: Date
      +percentualConcluido: real
      +detalhamento
    }

    class ItemExecucao {
      +percentual: real
      +descricao
      +dataExecucao: Date
    }

    Usuario "1" --> "0..*" Tarefa : possui
    Tarefa "1" *-- "1..*" ItemExecucao : compostaPor
```
