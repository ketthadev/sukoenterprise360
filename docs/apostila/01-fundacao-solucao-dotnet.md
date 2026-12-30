# Fundação: repositório e solução .NET

Cobre as fatias 0.1 e 0.2.
Marcas: **[Implementado]** feito no projeto · **[Estudado]** só teoria · **[A praticar]** ainda por fazer.

## Conceito

- **SDK x runtime:** o SDK compila e traz a CLI `dotnet`; o runtime só executa.
- **`global.json`:** fixa o SDK usado em uma pasta. Sem ele, a CLI usa o mais novo instalado.
- **Projeto (`.csproj`):** unidade de compilação, gera um assembly.
- **Solução (`.slnx`):** lista de projetos para compilar e testar juntos. Não tem código. `.slnx` é o formato XML
  que substitui o `.sln`.
- **Referência de projeto:** permite a um projeto usar o código de outro, em um só sentido.
- **Estados no Git:** *untracked* (o Git vê, não acompanha) → *staged* (vai no próximo commit) → *committed*.

## Aplicação no projeto

Precisamos de um build que se comporte igual na sua máquina e, depois, no pipeline; de uma API separada dos
testes; e de um histórico que conte o que mudou, em um repositório que será público.

## Funcionamento

`dotnet build` na raiz encontra a solução, restaura os pacotes NuGet e compila na ordem das referências (API,
depois testes). `dotnet test` compila e executa os projetos de teste.

No `Program.cs` há duas fases, separadas por `builder.Build()` **[Estudado]**:

1. **Serviços:** o que entra no contêiner de injeção de dependência.
2. **Pipeline:** os middlewares por que cada requisição passa, **na ordem escrita**.

## Implementação [Implementado]

### 0.1 Repositório e SDK

```powershell
git init -b main                 # cria o repositório com a branch main
dotnet new globaljson --sdk-version 10.0.404 --roll-forward latestFeature
dotnet --version                 # deve mostrar 10.0.x
dotnet new gitignore             # ignora bin/, obj/ etc.
git config user.email "SEU-ID+USUARIO@users.noreply.github.com"   # só neste repositório
git add global.json .gitignore docs/PLANEJAMENTO.md   # o planejamento já existia na pasta
git commit -m "chore: initial repository setup"
```

### 0.2 Solução

```powershell
git switch -c chore/solution-skeleton
dotnet new sln --name SukoEnterprise360
dotnet new webapi --use-controllers -n SukoEnterprise360.Api -o src/SukoEnterprise360.Api
dotnet new xunit -n SukoEnterprise360.Api.Tests -o tests/SukoEnterprise360.Api.Tests
dotnet sln add src/SukoEnterprise360.Api tests/SukoEnterprise360.Api.Tests
dotnet add tests/SukoEnterprise360.Api.Tests reference src/SukoEnterprise360.Api
dotnet build
dotnet test
dotnet run --project src/SukoEnterprise360.Api    # testar /weatherforecast e /openapi/v1.json
```

Depois, removemos o exemplo do template (`WeatherForecastController.cs`, `WeatherForecast.cs` e o arquivo
`.http`), rodamos build e teste de novo e fizemos o commit
`chore: add solution with API and test projects`.

## Código

`global.json`: `latestFeature` aceita versões mais novas dentro do 10.0, nunca o 11.

```json
{
  "sdk": {
    "version": "10.0.404",
    "rollForward": "latestFeature"
  }
}
```

`Program.cs` após a limpeza (comentários nossos):

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Serviços
builder.Services.AddControllers();   // habilita classes Controller
builder.Services.AddOpenApi();       // gera a descrição da API

var app = builder.Build();

// 2. Pipeline, na ordem
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                // /openapi/v1.json só em desenvolvimento
}

app.UseHttpsRedirection();
app.UseAuthorization();              // ainda sem autenticação: não protege nada
app.MapControllers();                // liga as rotas aos controllers

app.Run();
```

No projeto de testes, a ligação com a API:

```xml
<ProjectReference Include="..\..\src\SukoEnterprise360.Api\SukoEnterprise360.Api.csproj" />
```

## Decisões técnicas

| Decisão | Alternativa | Motivo |
|---|---|---|
| .NET 10 | .NET 11, também instalado | 10 é LTS |
| Controllers | Minimal APIs (recomendação inicial) | Escolha sua; muito presente em sistemas existentes |
| xUnit 2.9 | xUnit v3 | É o que o template `xunit` do SDK gera; v3 não foi avaliado |
| Só API e testes | Criar já `Domain`, `Infrastructure`, `Functions` | Projetos nascem quando houver código |
| Conventional Commits | Mensagens livres | Histórico legível |

## Problemas encontrados

| Situação | Solução |
|---|---|
| A CLI usava o SDK 11 | `global.json` |
| Git sem branch inicial padrão configurada | `git init -b main` |
| E-mail pessoal ficaria exposto nos commits | E-mail `noreply` do GitHub, antes do primeiro commit |

## Revisão

1. O que acontece sem o `global.json` em uma máquina com os SDKs 10 e 11?
2. Por que os testes referenciam a API, e não o contrário?
3. Qual a diferença entre registrar um serviço e adicionar um middleware?
4. Um arquivo foi alterado depois do `git add`. O que entra no commit?
5. Por que separar em dois commits o código e o `CLAUDE.md`?

<details>
<summary>Gabarito</summary>

1. A CLI usa o 11.
2. A API vai para produção e não pode depender de código de teste.
3. O serviço fica disponível para injeção; o middleware processa requisições, em ordem.
4. A versão do momento do `git add`. É preciso adicionar de novo para incluir a alteração.
5. São mudanças independentes, que podem ser revisadas e revertidas separadamente.
</details>

## Reconstrução [A praticar]

1. Em uma pasta temporária, recrie a estrutura sem consultar os comandos acima. Critério: `dotnet --version` mostra
   10.0.x, `dotnet test` passa e `git status` não lista `bin/` nem `obj/`.
2. Explique cada linha do `Program.cs` sem olhar.
3. Crie um terceiro projeto, uma class library, referencie-o na API e tente criar a referência de volta. Observe o
   erro e explique-o.
