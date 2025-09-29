```mermaid
classDiagram
    class Usuario {
      id
      nome
      email
      senhaHash
      perfil
    }

    class Tarefa {
      id
      nome
      prioridade: float
      dataLimite: Date
      percentualConcluido: int
      detalhamento
      status: Status
    }

    class ItemExecucao {
      id
      percentual: int
      descricao
      dataExecucao: Date
    }

    class Status {
      <<enumeration>>
      ABERTA
      EM_ANDAMENTO
      CONCLUIDA
    }

    Usuario "1" --> "0..*" Tarefa : possui
    Tarefa "1" *-- "0..*" ItemExecuca
