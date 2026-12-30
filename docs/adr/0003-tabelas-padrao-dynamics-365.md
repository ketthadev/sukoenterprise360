# 0003. Tabelas padrão do Dynamics 365 Customer Service

**Status:** aceita · **Data:** 29/12/2026

## Contexto

O atendimento pode ser modelado com tabelas próprias ou com as do Dynamics 365.

## Decisão

Usar Case (`incident`), Account e Contact e customizar o app Customer Service. Equipamento é tabela própria.

## Alternativa

Tabelas próprias em um Model-driven App novo: mais portável e sem depender de apps do Dynamics 365.

## Consequências

- Cenários próximos dos encontrados em empresas.
- Exige o trial do Customer Service: ambiente de desenvolvedor não instala apps do Dynamics 365.
- A solução só pode ser importada onde o app já estiver instalado.
- O ciclo do chamado precisa ser adaptado a status e status reason do Case.
