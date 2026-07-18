# Part 25 - Advanced .NET CRUD for Production

CRUD gets interesting after the endpoints work: authorization, query performance, auditability, tenancy, test coverage, observability, deployment, and architecture choices. This part is the "what a senior reviewer asks next" companion to Part 24.

---

## 161. Resource-Based Authorization: Owner/Admin Checks Inside CRUD Handlers

### Definition

Authentication says who the caller is; authorization says whether that caller may act on this specific resource (Topic 139). CRUD APIs need resource-based authorization because "is logged in" is rarely enough: users can edit their own tasks, project admins can edit project tasks, and support staff might read but not mutate.

### Use case 1: check ownership after loading the resource

```csharp
[HttpPut("{taskId:guid}")]
public async Task<IActionResult> Replace(
    Guid projectId, Guid taskId, UpdateTaskRequest request, CancellationToken ct)
{
    var task = await db.Tasks
        .Include(t => t.Project)
        .SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId, ct);
    if (task is null) return NotFound();

    var result = await authorization.AuthorizeAsync(User, task, "CanEditTask");
    if (!result.Succeeded) return Forbid();

    task.Title = request.Title.Trim();
    await db.SaveChangesAsync(ct);
    return NoContent();
}
```

**Explanation:** You often need the resource before you can authorize the action. A project member check cannot happen from a JWT role alone unless the token contains every project relationship, which it should not. Reviewers look for the order: load scoped resource, authorize against it, then mutate.

### Use case 2: an authorization handler owns the rule

```csharp
public sealed class CanEditTaskHandler : AuthorizationHandler<CanEditTaskRequirement, WorkTask>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        CanEditTaskRequirement requirement,
        WorkTask task)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        var isAdmin = context.User.IsInRole("admin");

        if (isAdmin || task.Project.OwnerUserId.ToString() == userId)
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}
```

**Explanation:** Scattered `if (User.IsInRole(...))` checks rot quickly. A named requirement makes the rule testable and findable. The senior nuance: return `404` when the caller should not know the resource exists, but `403` when they may know it exists and lack permission. Pick deliberately and keep it consistent.

---

## 162. Query Performance for CRUD Screens: Projections, Indexes, N+1, Keyset Pagination

### Definition

CRUD screens usually look simple: grids, filters, details pages, badges, counts. Their performance comes from SQL fundamentals (Topics 56, 64, 108) and EF habits (Topic 142): project only needed columns, avoid N+1, index for filters/sorts, and page predictably.

### Use case 1: project for the screen, not the entity graph

```csharp
var rows = await db.Tasks.AsNoTracking()
    .Where(t => t.ProjectId == projectId && t.Status == TaskStatus.Todo)
    .OrderBy(t => t.DueDate).ThenBy(t => t.Id)
    .Select(t => new TaskGridRow(
        t.Id,
        t.Title,
        t.Assignee.DisplayName,
        t.Comments.Count,
        t.DueDate))
    .Take(50)
    .ToListAsync(ct);
```

**Explanation:** This asks the database for exactly the grid shape. It avoids materializing full `WorkTask`, `User`, and `Comment` entities just to throw most columns away. In code review, `Include` on a read-only grid should prompt the question: "Could this be a projection instead?"

### Use case 2: index for the access pattern

```csharp
protected override void OnModelCreating(ModelBuilder b)
{
    b.Entity<WorkTask>()
        .HasIndex(t => new { t.ProjectId, t.Status, t.DueDate, t.Id });
}
```

```sql
-- The query shape the index supports:
WHERE project_id = @projectId AND status = @status
ORDER BY due_date, id
LIMIT 50
```

**Explanation:** Indexes are not decorations; they are answers to specific query shapes. The composite index starts with equality filters, then sort columns, then a unique tiebreaker. A senior answer includes reading `EXPLAIN ANALYZE`, not guessing (Topics 64 and 142).

---

## 163. Audit Fields, Soft Delete, and Global Query Filters

### Definition

Audit fields answer "who changed what and when." Soft delete answers "can we hide this without destroying it?" Global query filters centralize rules such as `DeletedAt == null` so every query does not have to remember them.

### Use case 1: audit fields set in SaveChanges

```csharp
public interface IAuditedEntity
{
    DateTimeOffset CreatedAt { get; set; }
    DateTimeOffset? UpdatedAt { get; set; }
    Guid CreatedByUserId { get; set; }
    Guid? UpdatedByUserId { get; set; }
}

public override Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    var now = clock.UtcNow;
    var userId = currentUser.Id;

    foreach (var entry in ChangeTracker.Entries<IAuditedEntity>())
    {
        if (entry.State == EntityState.Added)
            (entry.Entity.CreatedAt, entry.Entity.CreatedByUserId) = (now, userId);
        if (entry.State == EntityState.Modified)
            (entry.Entity.UpdatedAt, entry.Entity.UpdatedByUserId) = (now, userId);
    }

    return base.SaveChangesAsync(ct);
}
```

**Explanation:** Centralizing audit stamping prevents every endpoint from copying timestamp code and forgetting edge cases. The trade-off is that `DbContext` now depends on request context, so keep that dependency narrow and test it. This is DI lifetime discipline from Topic 129 applied to persistence.

### Use case 2: global filter for soft delete

```csharp
protected override void OnModelCreating(ModelBuilder b)
{
    b.Entity<WorkTask>()
        .HasQueryFilter(t => t.DeletedAt == null);
}

var deletedTasks = await db.Tasks
    .IgnoreQueryFilters()
    .Where(t => t.ProjectId == projectId && t.DeletedAt != null)
    .ToListAsync(ct);
```

**Explanation:** A global filter saves you from adding `DeletedAt == null` to every query. The senior warning is that filters are invisible at the call site. Admin screens, restore flows, unique indexes, and reporting jobs must intentionally opt out or account for the filter.

---

## 164. Multi-Tenancy: Tenant Scoping, Query Filters, Authorization, Data Leaks

### Definition

Multi-tenancy means one application serves multiple customer spaces. The CRUD danger is data leakage: a caller from Tenant A seeing, updating, or deleting Tenant B's rows. Tenant scoping must be enforced in queries, writes, and authorization.

### Use case 1: tenant-aware entities and filters

```csharp
public interface ITenantEntity
{
    Guid TenantId { get; set; }
}

public class AppDbContext(DbContextOptions<AppDbContext> options, ITenantContext tenant)
    : DbContext(options)
{
    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Project>().HasQueryFilter(p => p.TenantId == tenant.TenantId);
        b.Entity<WorkTask>().HasQueryFilter(t => t.TenantId == tenant.TenantId && t.DeletedAt == null);
    }
}
```

**Explanation:** Query filters can make tenant scoping the default, which is powerful and dangerous. It is powerful because ordinary queries cannot forget `TenantId`; dangerous because background jobs, admin operations, and migrations may need explicit tenant context. Senior reviewers ask how tenant context is created and whether it can be spoofed by a request header.

### Use case 2: never trust tenant ids from the body

```csharp
public record CreateProjectRequest(string Name);

var project = new Project
{
    Id = Guid.NewGuid(),
    TenantId = tenantContext.TenantId, // from auth/subdomain/verified membership, not JSON
    Name = request.Name.Trim()
};
```

**Explanation:** TenantId is server-owned. Letting clients post it is the multi-tenant version of mass assignment (Topic 152). In interviews, say the rule plainly: every query must be tenant-scoped, every insert must stamp tenant from trusted context, and cross-tenant admin paths must be exceptional and heavily tested.

---

## 165. Testing CRUD APIs: Unit, Integration, WebApplicationFactory, Testcontainers

### Definition

CRUD testing should cover pure rules with unit tests and HTTP/database behavior with integration tests. xUnit, WebApplicationFactory, and Testcontainers are the .NET stack covered in Topics 144-146.

### Use case 1: integration test the real API path

```csharp
[Fact]
public async Task Create_task_returns_201_and_persists_row()
{
    var client = factory.CreateClient();

    var response = await client.PostAsJsonAsync(
        "/api/projects/3fa85f64-5717-4562-b3fc-2c963f66afa6/tasks",
        new CreateTaskRequest("Write tests", null, null));

    response.StatusCode.Should().Be(HttpStatusCode.Created);
    response.Headers.Location.Should().NotBeNull();

    using var scope = factory.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    (await db.Tasks.CountAsync()).Should().Be(1);
}
```

**Explanation:** This test exercises routing, JSON, validation, DI, EF, and response codes in one pass. That is exactly what unit tests cannot prove. The senior line is knowing where to stop: do not test every EF query through HTTP, but do test the contract paths clients rely on.

### Use case 2: test failures, not just happy paths

```csharp
[Theory]
[InlineData("", HttpStatusCode.BadRequest)]
[InlineData("   ", HttpStatusCode.BadRequest)]
public async Task Create_task_rejects_invalid_title(string title, HttpStatusCode expected)
{
    var response = await client.PostAsJsonAsync(ProjectTasksUrl, new { title });
    response.StatusCode.Should().Be(expected);

    var problem = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
    problem!.Errors.Should().ContainKey("Title");
}
```

**Explanation:** CRUD APIs fail in predictable ways: invalid input, missing resource, forbidden resource, duplicate write, concurrency conflict. Good test suites pin those behaviors down. In interviews, mention that Testcontainers beats EF InMemory for relational behavior because constraints, transactions, and SQL translation matter (Topic 146).

---

## 166. Contract and Behavior Tests: OpenAPI, Status Codes, Validation Payloads

### Definition

Contract tests ensure the API still says what clients think it says. Behavior tests ensure the implementation actually follows that contract: status codes, headers, body shape, validation payloads, and auth requirements.

### Use case 1: assert the OpenAPI document exists and includes endpoints

```csharp
[Fact]
public async Task OpenApi_document_contains_task_routes()
{
    var json = await client.GetStringAsync("/openapi/v1.json");
    using var doc = JsonDocument.Parse(json);

    var paths = doc.RootElement.GetProperty("paths");
    paths.TryGetProperty("/api/projects/{projectId}/tasks", out _).Should().BeTrue();
    paths.TryGetProperty("/api/projects/{projectId}/tasks/{taskId}", out _).Should().BeTrue();
}
```

**Explanation:** OpenAPI (Topic 150) is useful only if it stays current. A small smoke test catches broken generation, missing route metadata, or accidental auth on the docs endpoint. Larger teams may add schema diffing in CI before publishing clients.

### Use case 2: status-code matrix tests

```csharp
public static TheoryData<string, HttpStatusCode> Cases => new()
{
    { "/api/projects/known/tasks/missing", HttpStatusCode.NotFound },
    { "/api/projects/forbidden/tasks/known", HttpStatusCode.Forbidden },
    { "/api/projects/known/tasks/conflict", HttpStatusCode.Conflict }
};

[Theory]
[MemberData(nameof(Cases))]
public async Task Task_endpoint_returns_contract_statuses(string url, HttpStatusCode expected)
{
    var response = await client.PutAsJsonAsync(url, ValidUpdate);
    response.StatusCode.Should().Be(expected);
}
```

**Explanation:** Status codes are part of the API, not implementation trivia. A frontend using React Query (Topic 104) may retry, invalidate, or show messages based on these codes. Senior reviewers like behavior tests because they let internals change while keeping the client contract stable.

---

## 167. Observability: Structured Logs, Correlation Ids, OpenTelemetry Traces/Metrics

### Definition

Observability is the ability to answer what happened in production without attaching a debugger. For CRUD APIs, that means structured logs (Topic 133/147), correlation ids, traces across DB and HTTP calls, and metrics for latency/error rates.

### Use case 1: log business events with useful fields

```csharp
logger.LogInformation(
    "Task {TaskId} in project {ProjectId} changed from {OldStatus} to {NewStatus}",
    task.Id,
    task.ProjectId,
    oldStatus,
    task.Status);
```

**Explanation:** The fields are the point. Searchable `TaskId`, `ProjectId`, and status values beat interpolated strings every time (Topic 133). Avoid logging entire request bodies; CRUD payloads often contain names, notes, customer data, or secrets.

### Use case 2: wire OpenTelemetry once

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation());
```

**Explanation:** Tracing shows whether a slow request spent time in ASP.NET middleware, EF SQL, or an outbound HTTP call (Topic 140). Metrics show trends: p95 latency, error rate, GC pressure, thread pool queueing. The senior answer to "the API is slow" starts with measurement, not rewriting LINQ for style.

---

## 168. Deployment Workflow: Docker, Appsettings, Secrets, CI, Migrations

### Definition

Production CRUD work includes the path to production: container build, environment-specific configuration, secret handling, CI checks, and database migrations. This is where Topic 110's migration discipline meets .NET's `dotnet publish` and configuration model (Topic 130).

### Use case 1: production-shaped Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish src/TaskTracker.Api/TaskTracker.Api.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "TaskTracker.Api.dll"]
```

**Explanation:** The SDK image builds; the smaller ASP.NET runtime image runs. Configuration comes from environment variables such as `ConnectionStrings__Default`, not committed production JSON. Reviewers check that secrets are not baked into the image and that the app can be promoted between environments unchanged.

### Use case 2: CI pipeline shape

```yaml
steps:
  - run: dotnet restore
  - run: dotnet build --configuration Release --no-restore
  - run: dotnet test --configuration Release --no-build
  - run: dotnet ef migrations script --idempotent --output migration.sql
  - run: docker build -t tasktracker-api:${{ github.sha }} .
```

**Explanation:** The minimum serious pipeline compiles, tests, produces a deployable artifact, and creates a reviewable migration script. Applying migrations automatically on app startup is convenient for demos but risky in multi-instance production. Senior teams usually apply migrations as a controlled release step with rollback planning.

---

## 169. Architecture Choices: Controllers vs Minimal APIs, Services vs Vertical Slices, MediatR, Repository vs DbContext

### Definition

Architecture is the set of trade-offs that keeps CRUD code understandable as it grows. ASP.NET Core lets you build with controllers or minimal APIs, transaction scripts or service classes, vertical slices or layered folders, direct `DbContext` or repositories, MediatR or plain method calls.

### Use case 1: a simple service is often enough

```csharp
public class TaskService(AppDbContext db, IClock clock)
{
    public async Task<TaskDetailDto> CreateAsync(Guid projectId, CreateTaskRequest request, CancellationToken ct)
    {
        var task = new WorkTask
        {
            Id = Guid.NewGuid(),
            ProjectId = projectId,
            Title = request.Title.Trim(),
            CreatedAt = clock.UtcNow
        };

        db.Tasks.Add(task);
        await db.SaveChangesAsync(ct);
        return task.ToDto();
    }
}
```

**Explanation:** A service class gives you a testable use-case boundary without forcing every project into MediatR or Clean Architecture. For small-to-medium CRUD systems, this is often the sweet spot. The reviewer question is whether logic has escaped into controllers, not whether the code uses the fanciest pattern.

### Use case 2: when vertical slices or MediatR help

```text
Features/
  Tasks/
    CreateTask.cs      // request, validator, handler
    UpdateTask.cs
    ListTasks.cs
    TaskMappings.cs
```

```csharp
public record CreateTask(Guid ProjectId, string Title) : IRequest<TaskDetailDto>;

public class CreateTaskHandler(AppDbContext db) : IRequestHandler<CreateTask, TaskDetailDto>
{
    public async Task<TaskDetailDto> Handle(CreateTask cmd, CancellationToken ct)
    {
        // use-case logic here
    }
}
```

**Explanation:** Vertical slices group code by feature instead of by technical layer, which can make large CRUD apps easier to navigate. MediatR (Topic 149) adds uniform pipelines for validation, logging, and transactions, but it also adds indirection and, as noted in the existing material, licensing context now matters. The senior answer is "use it when the pipeline and organization pay for the ceremony."

---

## 170. Capstone: Build a Production-Grade Task Tracker API

### Definition

The capstone is not a huge product. It is a deliberately boring CRUD API built to production standards: clear contracts, safe writes, tested behavior, observable operations, and a migration/deployment story.

### Use case 1: API and schema checklist

```text
Resources:
- Users: supplied by auth or seeded for the exercise
- Projects: Id, TenantId, Name, OwnerUserId, CreatedAt, UpdatedAt
- Tasks: Id, ProjectId, TenantId, Title, Description, Status, DueDate,
  RowVersion, CreatedAt, UpdatedAt, DeletedAt
- Comments: Id, TaskId, Body, CreatedByUserId, CreatedAt

Endpoints:
- GET    /api/projects
- POST   /api/projects
- GET    /api/projects/{projectId}/tasks?status=&search=&page=&pageSize=&sort=
- POST   /api/projects/{projectId}/tasks
- GET    /api/projects/{projectId}/tasks/{taskId}
- PUT    /api/projects/{projectId}/tasks/{taskId}
- PATCH  /api/projects/{projectId}/tasks/{taskId}
- DELETE /api/projects/{projectId}/tasks/{taskId}
- POST   /api/projects/{projectId}/tasks/{taskId}/restore
```

**Explanation:** This capstone forces the ordinary decisions that show job readiness: nested routes, DTOs, validation, projection, indexes, soft delete, ownership, and concurrency. Keep it small enough to finish, but serious enough that every endpoint has one non-happy-path test.

### Use case 2: production-readiness checklist

```text
Required:
- EF Core migrations with reviewed SQL
- DTOs for every request and response
- ProblemDetails for validation, not found, forbidden, conflict, and unexpected errors
- Pagination with max page size and stable ordering
- Resource-based authorization for project/task access
- Optimistic concurrency on task updates
- Integration tests using WebApplicationFactory + real database container
- Structured logs with correlation id
- OpenAPI document generated and tested
- Dockerfile and CI pipeline running build/test/migration script

Stretch:
- Idempotency key for POST /tasks
- Global filters for tenant and soft delete
- OpenTelemetry traces exported locally
- Keyset pagination for large task lists
- Outbox event when a task is completed
```

**Explanation:** This is the story to tell in interviews: "I built a CRUD API, but I treated it like production software." The capstone should prove you can handle the mid-level surface area and speak to senior trade-offs: write safety, data leaks, observability, deployment, and the cost of architecture choices.

---

**Back to:** [Part 24 - .NET CRUD APIs in Practice](24-dotnet-crud-apis.md) - [Extension README](README.md)
