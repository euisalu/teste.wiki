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
