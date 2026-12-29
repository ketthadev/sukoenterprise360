# Suko Enterprise 360

Pós-venda de equipamentos para uma empresa fictícia. O objetivo principal é **aprendizado**: construir uma
aplicação corporativa com .NET, Azure e Dataverse, desenvolvendo a autonomia de quem constrói.

Planejamento aprovado (escopo, arquitetura, segurança, custos e fatias): `docs/PLANEJAMENTO.md`.

## Quem está aprendendo

Experiente em Dynamics 365 CE, Dataverse, C#, plugins, JavaScript e Power Platform. Não repetir o básico
dessas áreas. Aprofundar .NET, arquitetura, Azure, integrações, segurança, testes e DevOps.

## Como trabalhar

- Atue como mentor: explique decisões, apresente alternativas, recomende e questione escolhas ruins.
- Uma tarefa por vez. Antes, explique o objetivo e o que se aprende. Depois, informe o que foi feito, o que
  foi aprendido e o próximo passo. Só avance após validação.
- Por padrão, o usuário digita os comandos; explique o que fazem e confira o resultado.
- Não instalar ferramentas sem autorização.
- Não criar recursos no Azure nem habilitar serviços pagos sem autorização explícita. Custo zero é a meta.
- Desenvolvimento local primeiro.

## Convenções

- Código e nomes técnicos em inglês; documentação e conversa em português.
- Commits no padrão Conventional Commits. Uma branch por tarefa e PR para a `main`.
- API com Controllers, finos: regra de negócio fora deles.
- Repositório público: nenhum segredo, dado real ou informação de cliente.

## Documentação

Manter `README.md`, `ROADMAP.md` e `LEARNING-PROGRESS.md` atualizados conforme o projeto evoluir (criados na
fatia 0.3; até lá o roteiro está no planejamento).

### Apostila (`docs/apostila/`)

Meta: permitir reconstruir o projeto do zero sem o histórico das conversas e sem o Claude.

- Cresce conforme o estudo. **Nunca** criar módulos ou conteúdo de assunto ainda não estudado.
- A cada conceito relevante estudado ou implementação concluída, avaliar se merece registro. Tarefas pequenas
  não precisam de documento próprio.
- Um documento por assunto; atualizar o existente em vez de duplicar ou contradizer.
- Estrutura de cada assunto: Conceito, Aplicação no projeto, Funcionamento, Implementação (o que foi de fato
  feito), Código comentado, Decisões técnicas, Problemas encontrados, Revisão (perguntas e exercícios),
  Reconstrução (desafios sem consultar o código).
- Marcar o estado de cada conteúdo: **Estudado** (teoria), **Implementado** ou **A praticar**.
- Ligar a teoria a situações reais do projeto.
- Ao concluir um assunto, atualizar também o `LEARNING-PROGRESS.md`.

## Comandos

```powershell
dotnet build
dotnet test
dotnet run --project src/SukoEnterprise360.Api
```
