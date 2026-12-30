# Suko Enterprise 360: planning

> **Status:** revision 3, **approved on 2026-12-29** (standard Dynamics 365 tables, Dynamics development and PCF
> scope, cost strategy). Includes the recommendations in section 12 and the items marked **(proposal)**.
> Limitations of the organization account will be handled when they show up.

## 1. Context

Main goal: learn to build an enterprise application with .NET, Azure and Dataverse. The business domain is the
vehicle. Claude acts as a mentor: explains and proposes, while you take part and write some of the code. No
deadline.

## 2. Product

After-sales service of a fictional company that sells equipment and maintains it at customer sites.

**Training goal:** develop senior engineering skills in .NET and Dynamics 365, understanding the mechanisms, not
just delivering the system.

**MVP personas:** client (uses the API) and agent (uses the customized Customer Service app). A technician is only
an assigned record.

**Dataverse model:** a ticket is a **Case** (`incident`), the client company is an **Account** and the person is a
**Contact**. Equipment is a custom table, with a lookup on Case.

**Functional requirements (proposal)**
1. A client opens a ticket for equipment owned by their own company.
2. A client lists and views their own company's tickets and their status.
3. A client requests cancellation; the agent accepts or refuses it.
4. An agent triages, assigns a technician, changes the status and adds notes.
5. Synchronization in both directions, with reprocessing of failures.

Lifecycle: Open, In triage, Assigned, In progress, Resolved; Cancelled.
The lifecycle is mapped to the Case *status* and *status reason*: the first four states are *Active*, Resolved is
*Resolved* and Cancelled is *Cancelled* (to be confirmed in the environment). The cancellation request is a custom
column on Case.

Companies, equipment and technicians come from an initial data load (seed). All data is fictional.

**Non-functional requirements (proposal)**
- A client never accesses another company's data (covered by tests).
- No ticket is lost if Dataverse is down; a repeated message doesn't duplicate a record.
- A status reaches the other side within 1 minute **while the services are running**. With the API or database
  "asleep" on free tiers, it may take longer.
- No secrets in the repository. End-to-end correlated logs. Cost close to zero.

**Out of the MVP:** web interface, technician app, attachments, notifications, SLA, dashboards, AI.

## 3. Architecture

```
Client -> ASP.NET Core API -> SQL (ticket + outbox)
                                 |
                          outbox publisher
                                 v
                 tickets-to-dataverse queue -> Function -> Dataverse (Web API)

Agent -> Model-driven App -> Dataverse -> Service Endpoint
                                               v
                 tickets-from-dataverse queue -> Function -> SQL
```

- **Ownership by field (decided):** SQL owns the opening data, client, equipment and cancellation request;
  Dataverse owns status, technician and notes.
- **Notes are internal (proposal):** the client sees the status, not the notes.
- **Simple modular monolith (proposal):** `Api`, `Application`, `Domain`, `Infrastructure`, `Functions` and tests.
  `Application` holds the use cases shared by the API and the Functions, and is created together with the
  Functions. No microservices, MediatR or generic repository until there is a problem that calls for them.

## 4. Costs

**Azure for Students is not free of charge.** It gives US$ 100 of credit for 12 months, renewable while eligible,
with no credit card. Anything beyond the free allowances consumes the credit; when it runs out, the services stop.
Allowed regions vary by subscription.

**Rules (decided):** cost doesn't remove a technology from the learning scope. Use the Azure for Students credit
wisely: local when that is enough, then the free offer or the lowest tier that works, and follow both estimated and
actual cost. **No paid resource is created without your authorization**, requested per resource, with name, SKU,
region, estimated cost and how to delete it. A budget with an alert comes before the first resource (the alert
**warns, it doesn't block**).

| Service | Proposed tier | Free allowance | When it can cost money | Confidence |
|---|---|---|---|---|
| App Service (API) | F1 | 60 CPU minutes/day, 1 GB | No charge on F1; once the quota is exceeded the app stops (403). No SLA; not supported for production | Official |
| Functions | Flex Consumption | 250 thousand executions and 100 thousand GB-s/month, only on a **paid** consumption subscription | If the allowance doesn't apply to students, it charges per use (I estimate cents). *Always ready* always charges: don't use it | Allowance official; price not confirmed |
| Storage (required by Functions) | Standard LRS | Don't assume any | Per GB and operation (cents) | Not checked |
| Azure SQL | Free serverless offer, **AutoPause** | 100 thousand vCore-s and 32 GB/month per database | Only if you choose "continue with charges" (can't be undone). When exhausted with AutoPause, the database stops until the next month | Official; student eligibility to be checked |
| Service Bus | Basic (queues only) | None | About US$ 0.05 per million operations. Listening on empty queues also counts | Official, old page |
| Key Vault | Standard | None | About US$ 0.03 per 10 thousand operations | Third party |
| Application Insights / Monitor | Pay-as-you-go, with a daily cap | About 5 GB/month | Ingestion above the allowance, alert rules, availability tests | Not checked |
| Azure OpenAI | Small model, pay-as-you-go | None | Per token. May be **unavailable** by region or quota | Price not checked |
| Entra ID / External ID, managed identity, Bicep | Free | Basic features | Premium features | Not checked |

Prices and allowances will be checked again in the Azure calculator before each creation.

**The free database trap:** 100 thousand vCore-s at 0.5 vCore is about **55 hours of active database per month**.
A process that queries the database every minute prevents the pause and uses up the allowance in a few days. That
is why the outbox publisher is triggered right after the write and only retries while something is pending; the
safety sweep runs every few hours. Open query tools (SSMS) also keep the database active.

## 5. Security: isolation between companies

It is present **from the first endpoint**, not in a later phase.

**Simulated identity, local only.** Instead of writing a "fake user" in the code, use `dotnet user-jwts`, an SDK
tool that issues real JWT tokens, signed with a key kept in your machine's *user secrets*, with the `company_id`
claim. The API validates them with the same `JwtBearer` used in production; later only the issuer changes.

Safeguards so it never leaves the machine:
- Configuration only in `appsettings.Development.json`; key only in *user secrets* (neither applies to other
  environments).
- The API **refuses to start** outside `Development` if the issuer is the local one or if there is no real issuer.
  A test covers this safeguard.
- In `Development`, it listens only on `localhost`.
- No deployment before real identity (which is why Entra comes **before** Azure in the roadmap).

**Isolation rules**

| Layer | Rule |
|---|---|
| Authentication | Every endpoint requires an authenticated user by default; without a valid `company_id`, 403 |
| Input | The company comes **only from the token**. No DTO, route or query accepts `companyId` |
| Reading | EF Core global filter by company (same intent as Dataverse business units) |
| Writing | The API fills in the company and checks that the equipment belongs to it |
| Database | Composite foreign key (company + equipment) blocks an invalid combination even with a bug |
| Response | Another company's resource returns 404, without revealing that it exists |
| Code | `IgnoreQueryFilters` forbidden in requests; synchronization uses a separate, explicit path |

**Mandatory tests (two companies):** list; get the other company's ID; open a ticket with the other company's
equipment; cancel the other company's ticket; token without the claim; forged `companyId` in the body.

In Dataverse, the agent sees all companies: they work for the service provider.

## 6. Dataverse and Service Bus integration

### Native Service Endpoint
It is a **registration inside Dataverse** that says "send the context of this event to that queue". No code.

1. Register the endpoint with the Plug-in Registration Tool (open it with `pac tool prt`, Windows): namespace,
   queue, **Queue** contract, **JSON** format, authentication with a **SAS key** from a policy that only has
   *send* permission on that queue. I found no managed identity support in the pages I read.
2. Register a *step* on it: `Update` message on the `incident` table, *filtering attributes* limited to status and
   technician, post-operation, **asynchronous**, deleting successfully completed jobs. A change only to notes is
   not sent.
3. When the agent saves, Dataverse creates a *system job* that publishes the `RemoteExecutionContext` to the queue.
4. The Function, with a Service Bus trigger, receives the message.

Limits: a body above 192 KB loses fields (parameters and images); **ordering is not guaranteed**.

**Dataverse is in the cloud and can't reach the local emulator.** The real return path needs a Service Bus
namespace in Azure, even with the Function running on your machine.

### Native x plugin

| Situation | Solution |
|---|---|
| Only notify the outside world that something changed | Native Service Endpoint (our return path) |
| Block an invalid status transition | First, *status reason transitions* (configuration; confirm in the environment) |
| Synchronous validation that configuration can't cover | Plugin |
| Choose or enrich the content before sending | Plugin that calls the endpoint |

The integration itself needs no plugin. Plugins come in through real business rules (below).

**To verify:** resolving a Case uses its own close operation, not a regular `Update`. Confirm that the return
*step* captures resolution and cancellation.

### Dynamics 365 development

| Scenario (proposal) | What you learn |
|---|---|
| Synchronous plugin: reject a Case whose equipment belongs to another Account | Pipeline, context, images, exceptions |
| Asynchronous plugin: small task after a Case changes (for learning) | System jobs, tracing, retries |
| Custom API: approve or refuse the cancellation request | Business operation callable from the app or outside |
| Custom Action: short comparison exercise | Recognizing what exists in current systems |
| PCF: sync status indicator on the Case form | Lifecycle, TypeScript, then React and Fluent UI |
| Forms, views, business rules, security roles | Customization and access control |
| Publisher, environment variables, managed and unmanaged solutions | ALM and deployment |

You register the plugins yourself in the Plugin Registration Tool. For each customization, first check whether the
standard feature (configuration or native control) already solves it.

### What the Functions do
The message is only a **notice**: "ticket X changed". The Function extracts the identifier, **reads the current
state at the source** and applies it to the destination. This applies to both directions.

- **Outbound:** reads SQL and writes to Dataverse **only the SQL-owned fields**, finding the record by an alternate
  key (the ticket ID).
- **Inbound:** reads Dataverse through the Web API and writes to SQL **only the Dataverse-owned fields**.

It costs one extra read, but makes message order mostly irrelevant and doesn't depend on the verbose format of
`RemoteExecutionContext`. The client sees the current status; we don't keep every intermediate state in the MVP.

**Function authentication to Dataverse:** *application user*. If the Azure subscription and Dataverse are in the
same tenant, managed identity; if they are in different tenants, an app registration in the Dataverse tenant is
needed (certificate or federated credential), to be validated.

## 7. Consistency and resilience

Delivery is **at least once**: duplicates will happen. The design tolerates them instead of trying to prevent them.
The Basic tier has no sessions (ordering) or duplicate detection.

| Problem | Handling |
|---|---|
| Write to the database succeeds and publishing fails | **Outbox**: ticket and message in the same transaction; marked as sent only after sending |
| Outbound duplicate | Alternate key. Create with `If-None-Match: *`; if it already exists, update only the SQL fields |
| Inbound duplicate or out of order | Write only if the `versionnumber` read is greater than the stored one, in the `UPDATE` itself |
| Transient failure (network, 429, 5xx, database waking up) | Reschedule a copy with growing delay (30 s, 2 min, 10 min, 1 h), respecting `Retry-After`, and complete the original |
| Permanent failure (invalid data) | Goes straight to the **dead-letter** queue with the reason |
| Attempts exhausted | Dead-letter |
| Service Bus down | The outbox accumulates and resends |
| Dataverse down (outbound) | Rescheduling; nothing is lost in SQL |
| Dataverse fails to publish | The system job retries and may end as *Failed* |
| Event lost despite everything | **Reconciliation**: fetches Dataverse rows changed since the last watermark and applies them with the same code |
| Reprocessing | Inspect the dead-letter queue, fix the cause, resend (safe, because of idempotency) |

**Concurrency:** in SQL, `rowversion` (a conflict becomes 409); in Dataverse, `If-Match` with ETag. If the client
cancels while the agent is working: cancellation is a **request** and the agent decides.

**Synchronization loops** are avoided by four rules:
1. Each side only writes to the copy the fields that belong to the other.
2. Applying a copy **doesn't create** an outbox message.
3. The Dataverse *step* filters only Dataverse-owned columns, which the outbound integration doesn't change after
   creation.
4. Same state or older version: write nothing.

An accepted cancellation goes back to SQL once and ends there.

## 8. Technical validation

Checked in documentation and on your machine. **Nothing was compiled**; the first slice of each technology
confirms it in practice.

| Item | Result |
|---|---|
| .NET 10 (LTS) | SDK 10.0.404 installed; 11 is also present, so pin it with `global.json` |
| EF Core 10 | Requires .NET 10. Supports SQL Server 2012+ and Azure SQL |
| Local SQL | LocalDB SQL Server 2025 (17.0) installed; instance created on first use. Align the *compatibility level* with Azure SQL |
| Azure Functions | Isolated with .NET 10 is supported, **except on Linux Consumption**: use Flex Consumption. Confirm Flex in the allowed regions |
| Core Tools 4.16.1 | Installed; validate when creating the first Function |
| Local storage | Azurite needed for Functions (installation to be authorized) |
| Plugins | .NET Framework 4.6.2 to 4.8 (no modern .NET). Choose the target when creating |
| `pac` 2.15.1 | Installed, runs on .NET 10 |
| Dataverse from .NET | Web API with `HttpClient` and `Azure.Identity` (proposal) |
| Service Bus emulator | Requires Docker and WSL. **Not needed** if we use the real Basic namespace |
| CI | GitHub Actions on Linux with SQL Server in a container |

### Critical change in the Developer Plan

The previous version of this plan relied on a free developer environment. **That is no longer valid.**
According to the [current documentation](https://learn.microsoft.com/en-us/power-platform/developer/plan):
- Since 2026-11-15, unmanaged developer environments can no longer be created.
- Only the **managed** environment remains, and running apps in it requires a **premium** license, including for
  the maker.
- The plan requires a **work or school** account; personal Gmail and Outlook don't qualify.

A developer environment also **can't install Dynamics 365 apps**. So we will use the
**Dynamics 365 Customer Service trial**:

- It lasts 30 days. A work account can extend it; a personal account can't
  ([Microsoft blog](https://www.microsoft.com/en-us/dynamics-365/blog/?p=177531)).
- The [trial FAQ](https://learn.microsoft.com/en-us/dynamics365/customer-service/implement/trial-faq) mentions
  signing up again after it ends, but don't count on it.
- Check the terms again before activating.
- **Open point:** testing the import of a managed solution needs a second environment; it isn't confirmed that we
  will have one.

Consequences for the design:
- Build the outbox, queues and Functions **first**, with a simulated Dataverse; activate the trial only after that.
- Prepare offline what is possible: tables and screens on paper, plugin logic with unit tests and PCF in the local
  *test harness*.
- Export the solution to Git at every step and document how to recreate the environment. The solution carries
  customizations, **not data**, and requires the Customer Service app installed in the target.
- Don't use an employer's or client's tenant.

## 9. Git, ALM and tests

**GitHub (decided):** protected `main`, one branch per task, PR with review, Issues and Projects, Actions.
Repository visibility: decision 2.

**Dataverse:** own publisher and prefix, standard Dynamics 365 tables (Case, Account, Contact) with customizations
plus custom tables, security roles, development in an unmanaged solution and export with `pac` to Git (including
the managed version).

**Tests:** from the first slice. Unit tests for the domain; API integration tests with real SQL; isolation between
companies; idempotency and failures in the Functions; manual end-to-end script.

## 10. Delivery slices

Each slice ends working, tested, documented and in a PR. At most **one new technology** at a time.

| Slice | Delivery | New topic |
|---|---|---|
| **0 Foundation** | | |
| 0.1 | `git init`, `global.json`, `.gitignore` | Local Git |
| 0.2 | Solution with empty API and test project; `build` and `test` | .NET structure |
| 0.3 | README, CLAUDE.md, first ADRs | Context in Claude Code |
| 0.4 | Remote repository and first PR | GitHub |
| 0.5 | Automatic build and test | Actions |
| **1 API** | | |
| 1.1 | Ticket and status rules, no database | Modeling, xUnit |
| 1.2 | Protected "who am I" endpoint and environment safeguards | JWT, `user-jwts` |
| 1.3 | Open a ticket with isolation, persisted | EF Core, LocalDB |
| 1.4 | List and view; cross-company tests | Integration tests |
| 1.5 | Request cancellation | Concurrency |
| **2 Messaging (simulated Dataverse)** | | |
| 2.1 | Outbox and fake publisher | Outbox pattern |
| 2.2 | Local Function processing a test notice; `Application` project | Functions, Azurite |
| 2.3 | Publish and consume on a real queue *(authorization)* | Service Bus, Azure CLI, budget |
| 2.4 | Duplicates, rescheduling and dead-letter | Resilience |
| **3 Dataverse (activates the trial)** | | |
| 3.1 | Environment, publisher, equipment table, Case columns, alternate key | Maker Portal |
| 3.2 | Customer Service app: forms, views, rules, status, roles; export solution | ALM, `pac` |
| 3.3 | Outbound: ticket shows up in the app | Web API, application user |
| **4 Return path** | | |
| 4.1 | Status from the app reaches the API | Service Endpoint |
| 4.2 | Reconciliation and end-to-end test with failures | Operations |
| **5 Dynamics development** | | |
| 5.1 | Synchronous validation plugin | Plugins, Plugin Registration Tool |
| 5.2 | Asynchronous plugin | Asynchronous execution, tracing |
| 5.3 | Cancellation Custom API; comparison with Custom Action | Custom API |
| 5.4 | First PCF control (can start offline) | TypeScript, PCF lifecycle |
| 5.5 | PCF with React and Fluent UI, packaged in the solution | React in PCF |
| 5.6 | Managed solutions, environment variables, deployment | ALM |
| 5.7 | Dataverse solution pipeline: export, pack and import with `pac` (importing depends on a target environment) | CI/CD for Dataverse |
| **6 Real identity** | Entra ID replaces the local token; link between user and company | Entra ID |
| **7 Azure** | | |
| 7.1 | Infrastructure in Bicep *(authorization)* | Bicep |
| 7.2 | Deploy API, Functions and database | App Service, Azure SQL |
| 7.3 | No plain-text secrets | Key Vault, managed identity |
| 7.4 | End-to-end tracing | Application Insights |
| 7.5 | Deploy through the pipeline | CD |
| **Later** | Web, attachments, technician app, AI and RAG | One at a time |

**Schedule risk:** phases 3 to 5 may not fit in a single trial. Activate only when you can dedicate a few
consecutive weeks.

## 11. Documentation

`README.md`, `CLAUDE.md`, `docs/adr/`, `ARCHITECTURE.md` and `LEARNING-PROGRESS.md`, created when they have
content. The roadmap lives in this file (no duplicate `ROADMAP.md`).

## 12. Approved decisions

| # | Decision | Recommendation |
|---|---|---|
| 1 | How to get Dataverse | Dynamics 365 Customer Service trial, activated in phase 3, with a school account (or your own test tenant, to be validated) |
| 2 | Public or private repository | Public: branch protection and Actions at no cost, and portfolio |
| 3 | Service Bus in phase 2 | Real Basic namespace (cents), without installing Docker |
| 4 | Simulated identity | `dotnet user-jwts` with the safeguards in section 5 |
| 5 | Synchronization | Notice and read of the current state |
| 6 | What the client sees | Status only; notes are internal |
| 7 | New phase order | Messaging before Dataverse; Entra before Azure; tests and CI from the start |
| 8 | Language | Code, documentation and conversation in English |
| 9 | Dataverse model | Standard Case, Account and Contact; customized Customer Service app |
| 10 | Cost | Low cost with prior approval; it doesn't reduce the learning scope |
| 11 | Attachments (Azure Storage beyond Functions) | Out of the MVP for now |
