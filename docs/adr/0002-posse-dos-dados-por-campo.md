# 0002. Posse dos dados por campo

**Status:** aceita · **Data:** 29/12/2026

## Contexto

O chamado existe no SQL e no Dataverse e é sincronizado nos dois sentidos. Sem um dono para cada dado, uma
atualização pode sobrescrever a outra ou gerar um ciclo.

## Decisão

- SQL é dono de abertura, cliente, equipamento e pedido de cancelamento.
- Dataverse é dono de status, técnico e notas.
- Cada lado só grava, na cópia, os campos que pertencem ao outro.

## Alternativas

Um único sistema como dono de tudo, ou "a última gravação vence".

## Consequências

- Conflitos e ciclos de sincronização ficam muito mais simples de evitar.
- A API não muda o status: o cliente apenas pede o cancelamento, e o atendente decide.
