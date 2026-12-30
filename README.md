# Suko Enterprise 360

Pós-venda de equipamentos para uma empresa fictícia: o cliente abre chamados por uma API .NET e o atendente os
trata no Dynamics 365 Customer Service. Projeto de estudo de .NET, Azure e Dynamics 365. Todos os dados são
fictícios.

## Estado atual

Fundação: solução com uma API ainda sem funcionalidades e um projeto de teste. Banco, integrações, Dataverse e
Azure não foram iniciados. Detalhes em [LEARNING-PROGRESS.md](LEARNING-PROGRESS.md).

## Arquitetura planejada

```
Cliente -> API ASP.NET Core -> SQL -> Service Bus -> Azure Function -> Dataverse
Atendente -> Customer Service -> Dataverse -> Service Bus -> Azure Function -> SQL
```

## Como rodar

Requer o SDK do .NET 10 (a versão está em [global.json](global.json)).

```powershell
dotnet build
dotnet test
dotnet run --project src/SukoEnterprise360.Api
```

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `src/` | Código da aplicação |
| `tests/` | Testes |
| `docs/` | Planejamento, decisões e apostila |

## Documentação

- [Planejamento e roteiro](docs/PLANEJAMENTO.md)
- [Decisões de arquitetura](docs/adr/)
- [Apostila](docs/apostila/)
