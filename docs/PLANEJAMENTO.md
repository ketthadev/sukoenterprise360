# Suko Enterprise 360: planejamento

> **Status:** revisão 3, **aprovada em 29/12/2026** (tabelas padrão do Dynamics 365, escopo de desenvolvimento
> Dynamics e PCF, estratégia de custo). Inclui as recomendações da seção 12 e os itens marcados **(proposta)**. Limitações da conta de organização serão tratadas quando aparecerem.

## 1. Contexto

Objetivo principal: aprender a construir uma aplicação corporativa com .NET, Azure e Dataverse. O domínio é o
veículo. Claude atua como mentor: explica, propõe, você participa e escreve parte do código. Sem prazo.

## 2. Produto

Pós-venda de uma empresa fictícia que vende e mantém equipamentos em clientes.

**Objetivo de formação:** desenvolver as habilidades de engenharia sênior em .NET e Dynamics 365, entendendo os
mecanismos, e não apenas entregar o sistema.

**Personas do MVP:** cliente (usa a API) e atendente (usa o app Customer Service, customizado). Técnico é só um
registro atribuído.

**Modelo no Dataverse:** chamado é o **Case** (`incident`), a empresa cliente é **Account** e a pessoa é
**Contact**. Equipamento é tabela própria, com lookup no Case.

**Requisitos funcionais (proposta)**
1. Cliente abre chamado para um equipamento da própria empresa.
2. Cliente lista e consulta os chamados da própria empresa e o status.
3. Cliente pede cancelamento; o atendente aceita ou recusa.
4. Atendente faz triagem, atribui técnico, muda status e anota.
5. Sincronização nos dois sentidos, com reprocessamento de falhas.

Ciclo: Aberto, Em triagem, Atribuído, Em atendimento, Resolvido; Cancelado.
O ciclo é mapeado para *status* e *status reason* do Case: os quatro primeiros estados ficam em *Active*,
Resolvido em *Resolved* e Cancelado em *Cancelled* (confirmar no ambiente). O pedido de cancelamento é uma coluna
própria no Case.

Empresas, equipamentos e técnicos entram por carga inicial (seed). Todos os dados são fictícios.

**Requisitos não funcionais (proposta)**
- Cliente nunca acessa dados de outra empresa (coberto por teste).
- Nenhum chamado se perde se o Dataverse estiver fora; mensagem repetida não duplica registro.
- Status chega ao outro lado em até 1 minuto **com os serviços ativos**. Com API ou banco "dormindo" nos
  planos gratuitos, pode demorar mais.
- Sem segredos no repositório. Logs correlacionados de ponta a ponta. Custo perto de zero.

**Fora do MVP:** interface web, app do técnico, anexos, notificações, SLA, indicadores, IA.

## 3. Arquitetura

```
Cliente -> API ASP.NET Core -> SQL (chamado + outbox)
                                  |
                        publicador da outbox
                                  v
                  fila tickets-to-dataverse -> Function -> Dataverse (Web API)

Atendente -> Model-driven App -> Dataverse -> Service Endpoint
                                                 v
                  fila tickets-from-dataverse -> Function -> SQL
```

- **Posse por campo (decidido):** SQL é dono de abertura, cliente, equipamento e pedido de cancelamento;
  Dataverse é dono de status, técnico e notas.
- **Notas são internas (proposta):** o cliente vê status, não as notas.
- **Monólito modular simples (proposta):** `Api`, `Application`, `Domain`, `Infrastructure`, `Functions` e testes.
  `Application` guarda os casos de uso compartilhados pela API e pelas Functions e nasce com as Functions. Sem
  microserviços, MediatR ou repositório genérico enquanto não houver um problema que os peça.

## 4. Custos

**Azure for Students não é gratuidade.** São US$ 100 de crédito por 12 meses, renovável com elegibilidade, sem
cartão. O que passa da parte gratuita consome o crédito; quando ele acaba, os serviços param. Regiões
permitidas variam por assinatura.

**Regras (decididas):** o custo não elimina uma tecnologia do escopo de aprendizado. Usar o crédito do Azure for
Students com inteligência: local quando bastar, depois oferta gratuita ou o menor nível que atenda, e acompanhar
o custo estimado e o real. **Nenhum recurso pago é criado sem sua autorização**, pedida por recurso, com nome, SKU, região, custo
estimado e como apagar. Orçamento com alerta antes do primeiro recurso (o alerta **avisa, não bloqueia**).

| Serviço | Nível proposto | Gratuito | Quando pode gerar custo | Confiança |
|---|---|---|---|---|
| App Service (API) | F1 | 60 min de CPU/dia, 1 GB | Sem cobrança no F1; estourou a cota, o app para (403). Sem SLA; não suportado para produção | Oficial |
| Functions | Flex Consumption | 250 mil execuções e 100 mil GB-s/mês, só em assinatura de consumo **paga** | Se a franquia não valer para estudante, cobra por uso (estimo centavos). *Always ready* cobra sempre: não usar | Franquia oficial; valor não confirmado |
| Storage (exigido pelas Functions) | Standard LRS | Não presumir | Por GB e operação (centavos) | Não conferido |
| Azure SQL | Oferta gratuita serverless, **AutoPause** | 100 mil vCore-s e 32 GB/mês por banco | Só se escolher "continuar pagando" (escolha sem volta). Ao esgotar com AutoPause, o banco para até o mês seguinte | Oficial; elegibilidade estudantil a conferir |
| Service Bus | Basic (só filas) | Nenhuma | Cerca de US$ 0,05 por milhão de operações. A escuta das filas vazias também conta | Oficial, página antiga |
| Key Vault | Standard | Nenhuma | Cerca de US$ 0,03 por 10 mil operações | Terceiros |
| Application Insights / Monitor | Por uso, com limite diário | Cerca de 5 GB/mês | Ingestão acima da franquia, regras de alerta, testes de disponibilidade | Não conferido |
| Azure OpenAI | Modelo pequeno, por uso | Nenhuma | Por token. Pode estar **indisponível** por região ou cota | Valor não conferido |
| Entra ID / External ID, managed identity, Bicep | Gratuito | Recursos básicos | Recursos premium | Não conferido |

Preços e franquias serão reconferidos na calculadora do Azure antes de cada criação.

**Armadilha do banco gratuito:** 100 mil vCore-s a 0,5 vCore são cerca de **55 horas de banco ativo por mês**.
Um processo que consulte o banco a cada minuto impede a pausa e esgota a franquia em poucos dias. Por isso o
publicador da outbox é acionado logo após a gravação e só insiste enquanto houver pendência; a varredura de
segurança roda de poucas em poucas horas. Ferramentas de consulta abertas (SSMS) também mantêm o banco ativo.

## 5. Segurança: isolamento entre empresas

Está presente **desde o primeiro endpoint**, não numa fase posterior.

**Identidade simulada, só local.** Em vez de escrever um "usuário falso" no código, usar `dotnet user-jwts`,
ferramenta do SDK que emite tokens JWT reais, assinados com uma chave guardada nos *user secrets* da sua
máquina, com a claim `company_id`. A API valida com o mesmo `JwtBearer` de produção; depois só troca o
emissor.

Travas para ela não sair da máquina:
- Configuração apenas em `appsettings.Development.json`; chave apenas em *user secrets* (nenhum dos dois vale em
  outro ambiente).
- A API **se recusa a iniciar** fora de `Development` se o emissor for o local ou se não houver emissor real.
  Um teste cobre essa trava.
- Em `Development`, escuta só em `localhost`.
- Nenhum deploy antes da identidade real (por isso Entra vem **antes** do Azure no roteiro).

**Regras de isolamento**

| Camada | Regra |
|---|---|
| Autenticação | Todo endpoint exige usuário autenticado por padrão; sem `company_id` válido, 403 |
| Entrada | A empresa vem **só do token**. Nenhum DTO, rota ou query aceita `companyId` |
| Leitura | Filtro global do EF Core por empresa (equivale, em intenção, às business units do Dataverse) |
| Escrita | A API preenche a empresa e confere se o equipamento é dela |
| Banco | Chave estrangeira composta (empresa + equipamento) impede combinação inválida mesmo com bug |
| Resposta | Recurso de outra empresa responde 404, sem revelar que existe |
| Código | `IgnoreQueryFilters` proibido em requisições; a sincronização usa um caminho separado e explícito |

**Testes obrigatórios (duas empresas):** listar; consultar o ID da outra; abrir chamado com equipamento da
outra; cancelar da outra; token sem claim; `companyId` forjado no corpo.

No Dataverse, o atendente vê todas as empresas: ele é da empresa prestadora.

## 6. Integração Dataverse e Service Bus

### Service Endpoint nativo
É um **cadastro dentro do Dataverse** que diz "envie o contexto de tal evento para tal fila". Sem código.

1. Registra-se o endpoint com a Plug-in Registration Tool (abre com `pac tool prt`, Windows): namespace, fila,
   contrato **Queue**, formato **JSON**, autenticação por **chave SAS** de uma política só com permissão de
   *envio* nessa fila. Não encontrei suporte a managed identity nas páginas lidas.
2. Registra-se um *step* nele: mensagem `Update` da tabela `incident`, *filtering attributes* apenas com status e
   técnico, pós-operação, **assíncrono**, apagando jobs concluídos com sucesso. Mudança só em notas não é enviada.
3. Quando o atendente salva, o Dataverse cria um *system job* que publica o `RemoteExecutionContext` na fila.
4. A Function, com gatilho de Service Bus, recebe a mensagem.

Limites: corpo acima de 192 KB perde campos (parâmetros e imagens); **não há garantia de ordem**.

**O Dataverse está na nuvem e não alcança o emulador local.** Para o retorno real é preciso um namespace Service
Bus no Azure, mesmo com a Function rodando na sua máquina.

### Nativo x plugin

| Situação | Solução |
|---|---|
| Só avisar o mundo externo que algo mudou | Service Endpoint nativo (nossa volta) |
| Impedir transição inválida de status | Primeiro, *status reason transitions* (configuração; confirmar no ambiente) |
| Validação síncrona que a configuração não cobre | Plugin |
| Escolher ou enriquecer o conteúdo antes de enviar | Plugin que chama o endpoint |

A integração em si não precisa de plugin. Os plugins entram por regras de negócio reais (abaixo).

**A verificar:** resolver um Case usa uma operação própria de fechamento, e não um `Update` comum. Confirmar que o
*step* da volta captura a resolução e o cancelamento.

### Desenvolvimento Dynamics 365

| Cenário (proposta) | O que se aprende |
|---|---|
| Plugin síncrono: recusar Case cujo equipamento é de outro Account | Pipeline, contexto, imagens, exceções |
| Plugin assíncrono: pequena tarefa após mudança no Case (didático) | System jobs, tracing, novas tentativas |
| Custom API: aprovar ou recusar o pedido de cancelamento | Operação de negócio chamável pelo app ou de fora |
| Custom Action: exercício curto de comparação | Reconhecer o que existe em sistemas atuais |
| PCF: indicador de sincronização no formulário do Case | Ciclo de vida, TypeScript, depois React e Fluent UI |
| Formulários, views, business rules, security roles | Customização e controle de acesso |
| Publisher, environment variables, soluções managed e unmanaged | ALM e implantação |

Os plugins são registrados por você na Plugin Registration Tool. Para cada customização, avaliar antes se o recurso
padrão (configuração ou controle nativo) já resolve.

### O que as Functions fazem
A mensagem é só um **aviso**: "o chamado X mudou". A Function extrai o identificador, **lê o estado atual na
origem** e aplica no destino. Vale para os dois sentidos.

- **Ida:** lê o SQL e grava no Dataverse **somente campos do SQL**, localizando o registro por uma chave
  alternativa (o ID do chamado).
- **Volta:** lê o Dataverse pela Web API e grava no SQL **somente campos do Dataverse**.

Custa uma leitura a mais, mas torna a ordem das mensagens pouco relevante e não depende do formato verboso do
`RemoteExecutionContext`. O cliente vê o status atual; não guardamos cada estado intermediário no MVP.

**Autenticação da Function no Dataverse:** *application user*. Se a assinatura Azure e o Dataverse estiverem no
mesmo tenant, managed identity; se estiverem em tenants diferentes, é preciso um app registration no tenant do
Dataverse (certificado ou credencial federada), a validar.

## 7. Consistência e resiliência

A entrega é **pelo menos uma vez**: duplicatas vão acontecer. O desenho as tolera, não tenta impedi-las.
O plano Basic não tem sessões (ordem) nem deduplicação.

| Problema | Tratamento |
|---|---|
| Gravar no banco e falhar ao publicar | **Outbox**: chamado e mensagem na mesma transação; marca como enviada só após o envio |
| Duplicata na ida | Chave alternativa. Criação com `If-None-Match: *`; se já existe, atualiza só os campos do SQL |
| Duplicata ou desordem na volta | Grava apenas se o `versionnumber` lido for maior que o guardado, no próprio `UPDATE` |
| Falha temporária (rede, 429, 5xx, banco acordando) | Reagenda uma cópia com espera crescente (30 s, 2 min, 10 min, 1 h), respeitando `Retry-After`, e conclui a original |
| Falha permanente (dado inválido) | Vai direto à **dead-letter** com o motivo |
| Tentativas esgotadas | Dead-letter |
| Service Bus fora | A outbox acumula e reenvia |
| Dataverse fora (ida) | Reagendamento; nada se perde no SQL |
| Falha do Dataverse ao publicar | O system job tenta de novo e pode terminar como *Failed* |
| Evento perdido apesar de tudo | **Reconciliação**: busca linhas do Dataverse alteradas desde a última marca e aplica pelo mesmo código |
| Reprocessar | Inspecionar a dead-letter, corrigir a causa, reenviar (seguro, por causa da idempotência) |

**Concorrência:** no SQL, `rowversion` (conflito vira 409); no Dataverse, `If-Match` com ETag. Cliente cancela
enquanto o atendente trabalha: o cancelamento é um **pedido** e o atendente decide.

**Ciclos de sincronização** são evitados por quatro regras:
1. Cada lado só grava na cópia os campos que pertencem ao outro.
2. Aplicar uma cópia **não gera** mensagem na outbox.
3. O *step* do Dataverse filtra só as colunas do Dataverse, que a integração de ida não altera após a criação.
4. Estado igual ou versão antiga: não grava nada.

O aceite de um cancelamento volta uma vez para o SQL e termina ali.

## 8. Validação técnica

Conferência em documentação e na sua máquina. **Nada foi compilado**; a primeira fatia de cada tecnologia
confirma na prática.

| Item | Resultado |
|---|---|
| .NET 10 (LTS) | SDK 10.0.404 instalado; há também o 11, então fixar com `global.json` |
| EF Core 10 | Exige .NET 10. Suporta SQL Server 2012+ e Azure SQL |
| SQL local | LocalDB SQL Server 2025 (17.0) instalado; instância criada no primeiro uso. Alinhar o *compatibility level* com o Azure SQL |
| Azure Functions | Isolated com .NET 10 é suportado, **exceto em Linux Consumption**: usar Flex Consumption. Confirmar Flex nas regiões permitidas |
| Core Tools 4.16.1 | Instalado; validar ao criar a primeira Function |
| Storage local | Azurite necessário para as Functions (instalação a autorizar) |
| Plugins | .NET Framework 4.6.2 a 4.8 (não aceita .NET moderno). Decidir o alvo ao criar |
| `pac` 2.15.1 | Instalado, roda em .NET 10 |
| Dataverse a partir do .NET | Web API com `HttpClient` e `Azure.Identity` (proposta) |
| Emulador de Service Bus | Exige Docker e WSL. **Dispensável** se usarmos o namespace Basic real |
| CI | GitHub Actions em Linux com SQL Server em contêiner |

### Mudança crítica no Developer Plan

A versão anterior deste plano contava com um ambiente de desenvolvedor gratuito. **Isso deixou de valer.**
Segundo a [documentação atual](https://learn.microsoft.com/en-us/power-platform/developer/plan):
- Desde 15/11/2026 não se criam mais ambientes de desenvolvedor não gerenciados.
- Só há o ambiente **gerenciado**, e executar apps nele exige licença **premium**, inclusive para o criador.
- O plano exige conta de **trabalho ou escola**; Gmail e Outlook pessoais não servem.

Um ambiente de desenvolvedor também **não instala apps do Dynamics 365**. Por isso usaremos o
**trial do Dynamics 365 Customer Service**:

- Dura 30 dias. Conta de trabalho pode estender; conta pessoal não
  ([blog da Microsoft](https://www.microsoft.com/en-us/dynamics-365/blog/?p=177531)).
- A [FAQ do trial](https://learn.microsoft.com/en-us/dynamics365/customer-service/implement/trial-faq) menciona
  novo cadastro após o fim, mas não contar com isso.
- Reconferir as condições antes de ativar.
- **Ponto em aberto:** testar a importação de uma solução managed exige um segundo ambiente; não está confirmado
  que teremos um.

Consequências no desenho:
- Construir outbox, filas e Functions **antes**, com um Dataverse simulado; ativar o trial só depois.
- Preparar offline o que der: tabelas e telas no papel, lógica de plugin com testes unitários e PCF no *test
  harness* local.
- Exportar a solução para o Git a cada avanço e documentar os passos para recriar o ambiente. A solução leva
  customizações, **não dados**, e exige o app Customer Service instalado no destino.
- Não usar tenant de empregador ou de cliente.

## 9. Git, ALM e testes

**GitHub (decidido):** `main` protegida, branch por tarefa, PR com revisão, Issues e Projects, Actions.
Visibilidade do repositório: decisão 2.

**Dataverse:** publisher e prefixo próprios, tabelas padrão do Dynamics 365 (Case, Account, Contact) com
customizações e tabelas próprias, security roles, desenvolvimento em solução não gerenciada e exportação com `pac`
para o Git (incluindo a versão managed).

**Testes:** desde a primeira fatia. Unitários para o domínio; integração da API com SQL real; isolamento entre
empresas; idempotência e falhas das Functions; roteiro manual ponta a ponta.

## 10. Fatias de entrega

Cada fatia termina funcionando, testada, documentada e em um PR. No máximo **uma tecnologia nova** por vez.

| Fatia | Entrega | Novidade |
|---|---|---|
| **0 Fundação** | | |
| 0.1 | `git init`, `global.json`, `.gitignore` | Git local |
| 0.2 | Solução com API vazia e projeto de teste; `build` e `test` | Estrutura .NET |
| 0.3 | README, CLAUDE.md, primeiros ADRs | Contexto no Claude Code |
| 0.4 | Repositório remoto e primeiro PR | GitHub |
| 0.5 | Build e teste automáticos | Actions |
| **1 API** | | |
| 1.1 | Chamado e regras de status, sem banco | Modelagem, xUnit |
| 1.2 | Endpoint protegido "quem sou eu" e travas de ambiente | JWT, `user-jwts` |
| 1.3 | Abrir chamado com isolamento, persistido | EF Core, LocalDB |
| 1.4 | Listar e consultar; testes entre empresas | Testes de integração |
| 1.5 | Pedir cancelamento | Concorrência |
| **2 Mensageria (Dataverse simulado)** | | |
| 2.1 | Outbox e publicador falso | Padrão outbox |
| 2.2 | Function local processando um aviso de teste; projeto `Application` | Functions, Azurite |
| 2.3 | Publicação e consumo em fila real *(autorização)* | Service Bus, Azure CLI, orçamento |
| 2.4 | Duplicatas, reagendamento e dead-letter | Resiliência |
| **3 Dataverse (ativa o trial)** | | |
| 3.1 | Ambiente, publisher, tabela de equipamento, colunas no Case, chave alternativa | Maker Portal |
| 3.2 | App Customer Service: formulários, views, regras, status, roles; exportar solução | ALM, `pac` |
| 3.3 | Ida: chamado aparece no app | Web API, application user |
| **4 Volta** | | |
| 4.1 | Status do app chega à API | Service Endpoint |
| 4.2 | Reconciliação e teste ponta a ponta com falhas | Operação |
| **5 Desenvolvimento Dynamics** | | |
| 5.1 | Plugin síncrono de validação | Plugins, Plugin Registration Tool |
| 5.2 | Plugin assíncrono | Execução assíncrona, tracing |
| 5.3 | Custom API de cancelamento; comparação com Custom Action | Custom API |
| 5.4 | Primeiro controle PCF (pode começar offline) | TypeScript, ciclo de vida do PCF |
| 5.5 | PCF com React e Fluent UI, empacotado na solução | React no PCF |
| 5.6 | Soluções managed, environment variables, implantação | ALM |
| 5.7 | Pipeline da solução Dataverse: exportar, empacotar e importar com `pac` (a importação depende de um ambiente de destino) | CI/CD para Dataverse |
| **6 Identidade real** | Entra ID no lugar do token local; ligação usuário e empresa | Entra ID |
| **7 Azure** | | |
| 7.1 | Infraestrutura em Bicep *(autorização)* | Bicep |
| 7.2 | Deploy da API, Functions e banco | App Service, Azure SQL |
| 7.3 | Segredos sem texto puro | Key Vault, managed identity |
| 7.4 | Rastreio de ponta a ponta | Application Insights |
| 7.5 | Deploy pelo pipeline | CD |
| **Depois** | Web, anexos, app do técnico, IA e RAG | Uma por vez |

**Risco de prazo:** as fases 3 a 5 podem não caber em um único trial. Ativar só quando você puder dedicar algumas
semanas seguidas.

## 11. Documentação

`README.md`, `CLAUDE.md`, `docs/adr/`, `ARCHITECTURE.md` e `LEARNING-PROGRESS.md`, criados quando tiverem
conteúdo. O roteiro fica neste arquivo (sem `ROADMAP.md` duplicado).

## 12. Decisões aprovadas

| # | Decisão | Recomendação |
|---|---|---|
| 1 | Como obter o Dataverse | Trial do Dynamics 365 Customer Service, ativado na fase 3, com conta escolar (ou de um tenant próprio de teste, a validar) |
| 2 | Repositório público ou privado | Público: proteção de branch e Actions sem custo, e portfólio |
| 3 | Service Bus na fase 2 | Namespace Basic real (centavos), sem instalar Docker |
| 4 | Identidade simulada | `dotnet user-jwts` com as travas da seção 5 |
| 5 | Sincronização | Aviso e leitura do estado atual |
| 6 | O que o cliente vê | Só status; notas internas |
| 7 | Nova ordem das fases | Mensageria antes do Dataverse; Entra antes do Azure; testes e CI desde o início |
| 8 | Idioma | Código e nomes técnicos em inglês; documentação em português |
| 9 | Modelo no Dataverse | Case, Account e Contact padrão; app Customer Service customizado |
| 10 | Custo | Baixo custo com aprovação prévia; não reduz o escopo de aprendizado |
| 11 | Anexos (Azure Storage além das Functions) | Fora do MVP por enquanto |
