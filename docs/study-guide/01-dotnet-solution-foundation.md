# Foundation: repository and .NET solution

Covers slices 0.1 and 0.2.
Marks: **[Implemented]** done in the project · **[Studied]** theory only · **[To practice]** still to do.

## Concept

- **SDK x runtime:** the SDK compiles and brings the `dotnet` CLI; the runtime only runs.
- **`global.json`:** pins the SDK used in a folder. Without it, the CLI uses the newest one installed.
- **Project (`.csproj`):** compilation unit, produces one assembly.
- **Solution (`.slnx`):** list of projects to build and test together. It has no code. `.slnx` is the XML format
  that replaces `.sln`.
- **Project reference:** lets a project use another one's code, in one direction only.
- **States in Git:** *untracked* (Git sees it but doesn't follow it) → *staged* (goes into the next commit) →
  *committed*.

## How it applies to the project

We need a build that behaves the same on your machine and, later, in the pipeline; an API kept separate from the
tests; and a history that tells what changed, in a repository that is public.

## How it works

`dotnet build` in the root finds the solution, restores the NuGet packages and compiles in reference order (API,
then tests). `dotnet test` builds and runs the test projects.

`Program.cs` has two phases, separated by `builder.Build()` **[Studied]**:

1. **Services:** what goes into the dependency injection container.
2. **Pipeline:** the middlewares every request goes through, **in the written order**.

## Implementation [Implemented]

### 0.1 Repository and SDK

```powershell
git init -b main                 # creates the repository with a main branch
dotnet new globaljson --sdk-version 10.0.404 --roll-forward latestFeature
dotnet --version                 # should show 10.0.x
dotnet new gitignore             # ignores bin/, obj/ etc.
git config user.email "YOUR-ID+USER@users.noreply.github.com"   # this repository only
git add global.json .gitignore docs/PLANEJAMENTO.md   # the plan's file name at that time
git commit -m "chore: initial repository setup"
```

### 0.2 Solution

```powershell
git switch -c chore/solution-skeleton
dotnet new sln --name SukoEnterprise360
dotnet new webapi --use-controllers -n SukoEnterprise360.Api -o src/SukoEnterprise360.Api
dotnet new xunit -n SukoEnterprise360.Api.Tests -o tests/SukoEnterprise360.Api.Tests
dotnet sln add src/SukoEnterprise360.Api tests/SukoEnterprise360.Api.Tests
dotnet add tests/SukoEnterprise360.Api.Tests reference src/SukoEnterprise360.Api
dotnet build
dotnet test
dotnet run --project src/SukoEnterprise360.Api    # test /weatherforecast and /openapi/v1.json
```

Then we removed the template sample (`WeatherForecastController.cs`, `WeatherForecast.cs` and the `.http` file),
ran build and test again and made the commit `chore: add solution with API and test projects`.

## Code

`global.json`: `latestFeature` accepts newer versions within 10.0, never 11.

```json
{
  "sdk": {
    "version": "10.0.404",
    "rollForward": "latestFeature"
  }
}
```

`Program.cs` after the cleanup (our comments):

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Services
builder.Services.AddControllers();   // enables Controller classes
builder.Services.AddOpenApi();       // generates the API description

var app = builder.Build();

// 2. Pipeline, in order
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                // /openapi/v1.json in development only
}

app.UseHttpsRedirection();
app.UseAuthorization();              // no authentication yet: protects nothing
app.MapControllers();                // connects routes to controllers

app.Run();
```

In the test project, the link to the API:

```xml
<ProjectReference Include="..\..\src\SukoEnterprise360.Api\SukoEnterprise360.Api.csproj" />
```

## Technical decisions

| Decision | Alternative | Reason |
|---|---|---|
| .NET 10 | .NET 11, also installed | 10 is LTS |
| Controllers | Minimal APIs (initial recommendation) | Your choice; very common in existing systems |
| xUnit 2.9 | xUnit v3 | It's what the SDK `xunit` template generates; v3 wasn't evaluated |
| Only API and tests | Creating `Domain`, `Infrastructure`, `Functions` already | Projects are born when there is code |
| Conventional Commits | Free-form messages | Readable history |

## Problems found

| Situation | Solution |
|---|---|
| The CLI was using SDK 11 | `global.json` |
| Git had no default initial branch configured | `git init -b main` |
| Personal e-mail would be exposed in commits | GitHub `noreply` e-mail, before the first commit |

## Review

1. What happens without `global.json` on a machine with SDKs 10 and 11?
2. Why do the tests reference the API, and not the other way around?
3. What is the difference between registering a service and adding a middleware?
4. A file was changed after `git add`. What goes into the commit?
5. Why put the code and `CLAUDE.md` in two separate commits?

<details>
<summary>Answers</summary>

1. The CLI uses 11.
2. The API goes to production and can't depend on test code.
3. A service becomes available for injection; a middleware processes requests, in order.
4. The version at the time of `git add`. You need to add it again to include the change.
5. They are independent changes, which can be reviewed and reverted separately.
</details>

## Rebuild [To practice]

1. In a temporary folder, recreate the structure without looking at the commands above. Success: `dotnet --version`
   shows 10.0.x, `dotnet test` passes and `git status` doesn't list `bin/` or `obj/`.
2. Explain each line of `Program.cs` without looking.
3. Create a third project, a class library, reference it from the API and try to create the reverse reference. Look
   at the error and explain it.
