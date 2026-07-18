# Part 24 - .NET CRUD APIs in Practice

This part fills the gap between "I know ASP.NET Core and EF Core" and "I can ship the ordinary business APIs most .NET teams maintain every day." The sample domain is a task tracker: users own projects, projects contain tasks, and the API exposes the predictable CRUD surface with the sharp edges called out.

---

## 151. RESTful CRUD Contracts: Routes, Status Codes, Request/Response Shape

### Definition

A CRUD contract is the public promise your API makes: route names, HTTP verbs, status codes, request bodies, response bodies, and error shapes. ASP.NET Core gives you the mechanics (Topic 131), but the engineering skill is choosing boring, consistent contracts that clients can depend on.

### Use case 1: the standard collection + item routes

```csharp
[ApiController]
[Route("api/projects/{projectId:guid}/tasks")]
public class TasksController(AppDbContext db) : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IReadOnlyList<TaskSummaryDto>>> List(Guid projectId, CancellationToken ct) =>
        await db.Tasks.AsNoTracking()
            .Where(t => t.ProjectId == projectId)
            .OrderBy(t => t.DueDate).ThenBy(t => t.Id)
            .Select(t => new TaskSummaryDto(t.Id, t.Title, t.Status, t.DueDate))
            .ToListAsync(ct);

    [HttpGet("{taskId:guid}")]
    public async Task<ActionResult<TaskDetailDto>> Get(Guid projectId, Guid taskId, CancellationToken ct) =>
        await db.Tasks.AsNoTracking()
            .Where(t => t.ProjectId == projectId && t.Id == taskId)
            .Select(t => new TaskDetailDto(t.Id, t.Title, t.Description, t.Status, t.DueDate))
            .SingleOrDefaultAsync(ct) is { } task
                ? Ok(task)
                : NotFound();
}
```

**Explanation:** The nested route says the resource belongs to a project, and every query enforces that relationship. Reviewers look for route constraints (`:guid`), stable ordering on list endpoints, `AsNoTracking` on reads (Topic 142), and cancellation tokens flowing into EF (Topic 136). The biggest CRUD bug is returning a task by `taskId` without checking `projectId`, accidentally letting callers cross project boundaries.

### Use case 2: status code vocabulary

```text
GET    /api/projects/{projectId}/tasks           -> 200 + list
GET    /api/projects/{projectId}/tasks/{taskId}  -> 200 or 404
POST   /api/projects/{projectId}/tasks           -> 201 + Location + created body
PUT    /api/projects/{projectId}/tasks/{taskId}  -> 200/204, 400, 404, 409
PATCH  /api/projects/{projectId}/tasks/{taskId}  -> 200/204, 400, 404, 409
DELETE /api/projects/{projectId}/tasks/{taskId}  -> 204 or 404
```

```csharp
return Results.Created($"/api/projects/{projectId}/tasks/{task.Id}",
    new TaskDetailDto(task.Id, task.Title, task.Description, task.Status, task.DueDate));
```

**Explanation:** Mid-level fluency is knowing the happy-path codes; senior fluency is being precise about the conflict and validation cases. `400` means the request is malformed or invalid, `404` means the resource is not visible to this caller, `409` means the request was valid but conflicted with current state, and `201` should point clients at the created resource. This is Topic 33's Express routing discipline translated into ASP.NET Core's typed result helpers.

---

## 152. DTOs, Mapping, and Mass Assignment Defense

### Definition

A DTO is the shape you expose at the API boundary. Entities model persistence and domain behavior; DTOs model what clients may send or see. The separation prevents mass assignment: a client smuggling fields like `OwnerId`, `IsAdminOnly`, or `DeletedAt` into a write request.

### Use case 1: separate request, response, and entity shapes

```csharp
public class WorkTask
{
    public Guid Id { get; set; }
    public Guid ProjectId { get; set; }
    public Guid CreatedByUserId { get; set; }
    public required string Title { get; set; }
    public string? Description { get; set; }
    public TaskStatus Status { get; set; } = TaskStatus.Todo;
    public DateOnly? DueDate { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset? DeletedAt { get; set; }
}

public record CreateTaskRequest(string Title, string? Description, DateOnly? DueDate);
public record TaskDetailDto(Guid Id, string Title, string? Description, TaskStatus Status, DateOnly? DueDate);

public static TaskDetailDto ToDto(this WorkTask task) =>
    new(task.Id, task.Title, task.Description, task.Status, task.DueDate);
```

**Explanation:** The client can choose `Title`, `Description`, and `DueDate`; the server chooses `ProjectId`, `CreatedByUserId`, `Status`, `CreatedAt`, and `DeletedAt`. That line is the entire security point. AutoMapper is covered in Topic 148, but hand mapping is often clearer for CRUD because it is compile-checked, searchable, and makes the allowlist obvious in code review.

### Use case 2: the mass assignment bug

```csharp
// Bad: binding directly to the entity lets the client set fields it should not control.
[HttpPost]
public async Task<ActionResult<TaskDetailDto>> Create(Guid projectId, WorkTask input, CancellationToken ct)
{
    db.Tasks.Add(input);               // input.ProjectId? input.CreatedByUserId? input.DeletedAt?
    await db.SaveChangesAsync(ct);
    return CreatedAtAction(nameof(Get), new { projectId, taskId = input.Id }, input.ToDto());
}

// Better: map from an explicit request allowlist.
var task = new WorkTask
{
    Id = Guid.NewGuid(),
    ProjectId = projectId,
    CreatedByUserId = currentUser.Id,
    Title = request.Title.Trim(),
    Description = request.Description,
    DueDate = request.DueDate,
    CreatedAt = clock.UtcNow
};
```

**Explanation:** This is the .NET version of Topic 92's "never spread `req.body` into a database write." Binding an EF entity from JSON feels productive until an attacker discovers every public setter. Senior reviewers ask: "Which fields are client-controlled, which are server-controlled, and where is that enforced?"

---

## 153. List Endpoints: Pagination, Filtering, Sorting, and Search

### Definition

List endpoints are where CRUD APIs quietly become production systems. They need bounded page sizes, deterministic ordering, explicit filters, and query shapes EF can translate to SQL (Topics 56, 64, and 142).

### Use case 1: offset pagination with bounded inputs

```csharp
public record TaskListQuery(
    TaskStatus? Status,
    string? Search,
    string Sort = "dueDate",
    int Page = 1,
    int PageSize = 25);

[HttpGet]
public async Task<ActionResult<PagedResult<TaskSummaryDto>>> List(
    Guid projectId, [FromQuery] TaskListQuery q, CancellationToken ct)
{
    var page = Math.Max(q.Page, 1);
    var pageSize = Math.Clamp(q.PageSize, 1, 100);

    IQueryable<WorkTask> query = db.Tasks.AsNoTracking()
        .Where(t => t.ProjectId == projectId && t.DeletedAt == null);

    if (q.Status is not null) query = query.Where(t => t.Status == q.Status);
    if (!string.IsNullOrWhiteSpace(q.Search))
        query = query.Where(t => EF.Functions.ILike(t.Title, $"%{q.Search}%"));

    query = q.Sort switch
    {
        "created" => query.OrderByDescending(t => t.CreatedAt).ThenBy(t => t.Id),
        "title" => query.OrderBy(t => t.Title).ThenBy(t => t.Id),
        _ => query.OrderBy(t => t.DueDate).ThenBy(t => t.Id)
    };

    var total = await query.CountAsync(ct);
    var items = await query.Skip((page - 1) * pageSize).Take(pageSize)
        .Select(t => new TaskSummaryDto(t.Id, t.Title, t.Status, t.DueDate))
        .ToListAsync(ct);

    return Ok(new PagedResult<TaskSummaryDto>(items, page, pageSize, total));
}
```

**Explanation:** The order of operations is the same mental model as SQL Topic 56: filter, sort, page, project. The senior details are the cap on `PageSize`, the unique tiebreaker on every sort, and the fact that projection happens before materialization. A reviewer should distrust `ToListAsync` in the middle of a list endpoint.

### Use case 2: keyset pagination for large feeds

```csharp
public record TaskCursor(DateOnly? DueDate, Guid Id);

var query = db.Tasks.AsNoTracking()
    .Where(t => t.ProjectId == projectId)
    .OrderBy(t => t.DueDate).ThenBy(t => t.Id);

if (cursor is not null)
{
    query = query.Where(t =>
        t.DueDate > cursor.DueDate ||
        (t.DueDate == cursor.DueDate && t.Id.CompareTo(cursor.Id) > 0));
}

var items = await query.Take(pageSize + 1)
    .Select(t => new TaskSummaryDto(t.Id, t.Title, t.Status, t.DueDate))
    .ToListAsync(ct);
```

**Explanation:** Offset pagination is fine for admin screens and small sets. Keyset pagination is what you reach for when page 500 must not scan the first 499 pages (Topic 9/64). The interview answer should include the trade-off: keyset is faster and stable under inserts, but it only supports "next page" style navigation, not arbitrary page numbers.

---

## 154. Create Endpoints: Validation, 201 Created, Location Headers

### Definition

A create endpoint accepts untrusted input, validates it, maps it into a server-owned entity, saves it, and returns `201 Created` with a `Location` pointing to the new resource. Validation belongs at the boundary (Topics 45, 131, and 148).

### Use case 1: create with validation and CreatedAtAction

```csharp
public record CreateTaskRequest(
    [property: Required, MaxLength(120)] string Title,
    [property: MaxLength(2000)] string? Description,
    DateOnly? DueDate);

[HttpPost]
public async Task<ActionResult<TaskDetailDto>> Create(
    Guid projectId, CreateTaskRequest request, CancellationToken ct)
{
    var exists = await db.Projects.AnyAsync(p => p.Id == projectId, ct);
    if (!exists) return NotFound();

    var task = new WorkTask
    {
        Id = Guid.NewGuid(),
        ProjectId = projectId,
        Title = request.Title.Trim(),
        Description = request.Description,
        DueDate = request.DueDate,
        CreatedAt = DateTimeOffset.UtcNow
    };

    db.Tasks.Add(task);
    await db.SaveChangesAsync(ct);

    return CreatedAtAction(nameof(Get),
        new { projectId, taskId = task.Id },
        task.ToDto());
}
```

**Explanation:** `[ApiController]` handles basic data annotation failures automatically with ProblemDetails (Topic 131), but the endpoint still owns existence checks and business validation. `CreatedAtAction` keeps the `Location` route tied to the actual action instead of a hand-built string. The reviewer question: "Can the client immediately follow the response to fetch what it created?"

### Use case 2: validation beyond annotations

```csharp
public class CreateTaskValidator : AbstractValidator<CreateTaskRequest>
{
    public CreateTaskValidator()
    {
        RuleFor(x => x.Title).NotEmpty().MaximumLength(120);
        RuleFor(x => x.DueDate)
            .Must(d => d is null || d >= DateOnly.FromDateTime(DateTime.UtcNow))
            .WithMessage("Due date cannot be in the past.");
    }
}
```

**Explanation:** Data annotations are fine for simple shape checks. FluentValidation (Topic 148) earns its keep when rules become conditional, cross-field, or database-backed. The senior posture is not "always use library X"; it is "validate at the boundary, keep validation testable, and avoid letting invalid state reach the inside."

---

## 155. Update Endpoints: PUT vs PATCH, Partial Updates, Idempotency

### Definition

`PUT` replaces the client's editable representation of a resource. `PATCH` changes selected fields. Both should be idempotent when possible: sending the same request twice should not produce two different outcomes (Topic 109's write-safety theme).

### Use case 1: PUT as full replacement of editable fields

```csharp
public record UpdateTaskRequest(
    [property: Required, MaxLength(120)] string Title,
    [property: MaxLength(2000)] string? Description,
    TaskStatus Status,
    DateOnly? DueDate);

[HttpPut("{taskId:guid}")]
public async Task<IActionResult> Replace(
    Guid projectId, Guid taskId, UpdateTaskRequest request, CancellationToken ct)
{
    var task = await db.Tasks
        .SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId, ct);
    if (task is null) return NotFound();

    task.Title = request.Title.Trim();
    task.Description = request.Description;
    task.Status = request.Status;
    task.DueDate = request.DueDate;

    await db.SaveChangesAsync(ct);
    return NoContent();
}
```

**Explanation:** PUT should be boring: load the row, mutate allowed fields, save. Do not `db.Update(requestMappedEntity)` with a detached entity unless you truly mean "mark every property modified." That shortcut often overwrites server-owned columns with defaults. Reviewers like this load-mutate-save pattern because EF's change tracker (Topic 141) can see exactly what changed.

### Use case 2: PATCH without mystery JSON magic

```csharp
public record PatchTaskRequest(
    string? Title,
    Optional<string?> Description,
    TaskStatus? Status,
    Optional<DateOnly?> DueDate);

public readonly record struct Optional<T>(bool HasValue, T? Value);

if (request.Title is not null) task.Title = request.Title.Trim();
if (request.Description.HasValue) task.Description = request.Description.Value;
if (request.Status is not null) task.Status = request.Status.Value;
if (request.DueDate.HasValue) task.DueDate = request.DueDate.Value;
```

**Explanation:** Partial updates need to distinguish "field omitted" from "field explicitly set to null." JSON Patch exists, but many CRUD APIs prefer a small explicit patch DTO because it is easier to validate, document, and test. The interview trade-off: JSON Patch is flexible for generic clients; explicit patch models are safer for business APIs.

---

## 156. Delete Endpoints: Hard Delete, Soft Delete, Restore, 204 vs 404

### Definition

Delete semantics are a product decision hidden inside a technical endpoint. Hard delete removes the row. Soft delete marks it as deleted. Restore is possible only if you kept the row. The API should make the chosen behavior explicit.

### Use case 1: hard delete for disposable rows

```csharp
[HttpDelete("{taskId:guid}")]
public async Task<IActionResult> Delete(Guid projectId, Guid taskId, CancellationToken ct)
{
    var deleted = await db.Tasks
        .Where(t => t.ProjectId == projectId && t.Id == taskId)
        .ExecuteDeleteAsync(ct);

    return deleted == 0 ? NotFound() : NoContent();
}
```

**Explanation:** `ExecuteDeleteAsync` (Topic 142) turns this into one SQL `DELETE` without loading the entity. That is perfect for simple rows with no domain behavior needed. The trade-off is also the warning: bypassing the entity means bypassing in-memory domain rules and EF change tracking events.

### Use case 2: soft delete and restore

```csharp
[HttpDelete("{taskId:guid}")]
public async Task<IActionResult> SoftDelete(Guid projectId, Guid taskId, CancellationToken ct)
{
    var task = await db.Tasks
        .SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId && t.DeletedAt == null, ct);
    if (task is null) return NotFound();

    task.DeletedAt = DateTimeOffset.UtcNow;
    await db.SaveChangesAsync(ct);
    return NoContent();
}

[HttpPost("{taskId:guid}/restore")]
public async Task<IActionResult> Restore(Guid projectId, Guid taskId, CancellationToken ct)
{
    var task = await db.Tasks.IgnoreQueryFilters()
        .SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId, ct);
    if (task is null) return NotFound();

    task.DeletedAt = null;
    await db.SaveChangesAsync(ct);
    return NoContent();
}
```

**Explanation:** Soft delete is useful for audit, undo, and legal workflows, but it infects every query unless you centralize it with global query filters (Topic 163). Senior engineers ask who can see deleted rows, whether unique indexes must ignore them, and whether "delete" should be idempotent by returning `204` even if the row is already gone.

---

## 157. ProblemDetails and Centralized Error Mapping

### Definition

ProblemDetails is the standard JSON error envelope from RFC 7807/9457: `type`, `title`, `status`, `detail`, and `instance`. ASP.NET Core already uses it for validation; production APIs should use one consistent error shape for domain and infrastructure failures too.

### Use case 1: map domain exceptions at the boundary

```csharp
public sealed class NotFoundException(string message) : Exception(message);
public sealed class ConflictException(string message) : Exception(message);

app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var ex = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        var status = ex switch
        {
            NotFoundException => StatusCodes.Status404NotFound,
            ConflictException => StatusCodes.Status409Conflict,
            _ => StatusCodes.Status500InternalServerError
        };

        await Results.Problem(
            title: status == 500 ? "An unexpected error occurred." : ex?.Message,
            statusCode: status,
            instance: context.Request.Path)
            .ExecuteAsync(context);
    });
});
```

**Explanation:** Controllers should not repeat try/catch blocks around every use case. Middleware (Topic 132) is the HTTP boundary, so it translates domain meaning into HTTP meaning. The senior detail: do not leak stack traces or database messages to clients, but do log them internally with correlation context (Topics 133 and 147).

### Use case 2: validation errors stay machine-readable

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": [ "The Title field is required." ],
    "DueDate": [ "Due date cannot be in the past." ]
  }
}
```

**Explanation:** Clients need field-level errors to put messages next to form controls. That is why returning `{ "error": "bad input" }` is not enough for real CRUD screens. Contract tests should pin this shape down so future refactors do not quietly break the frontend (Topic 166).

---

## 158. EF Core CRUD Patterns: Tracking, Attach/Update Pitfalls, Graph Updates

### Definition

EF Core's change tracker is a unit-of-work engine (Topic 141). CRUD code is safe when you understand when entities are tracked, when they are detached, and what EF thinks changed.

### Use case 1: load-mutate-save beats blind Update

```csharp
// Risky: every scalar property becomes modified, including defaults you did not intend.
var task = new WorkTask { Id = taskId, ProjectId = projectId, Title = request.Title };
db.Tasks.Update(task);
await db.SaveChangesAsync(ct);

// Safer: load the current row, then mutate allowed properties.
var existing = await db.Tasks.SingleOrDefaultAsync(t => t.Id == taskId && t.ProjectId == projectId, ct);
if (existing is null) return NotFound();

existing.Title = request.Title;
existing.Description = request.Description;
await db.SaveChangesAsync(ct);
```

**Explanation:** `Update` on a detached entity tells EF, "trust me, this whole object is the current truth." That can null out columns the request did not include. For normal CRUD endpoints, load-mutate-save is easier to review and plays well with concurrency tokens (Topic 160).

### Use case 2: graph updates need explicit child rules

```csharp
var project = await db.Projects
    .Include(p => p.Tasks)
    .SingleAsync(p => p.Id == projectId, ct);

foreach (var item in request.Tasks)
{
    var task = project.Tasks.SingleOrDefault(t => t.Id == item.Id);
    if (task is null)
    {
        project.Tasks.Add(new WorkTask { Id = Guid.NewGuid(), Title = item.Title });
    }
    else
    {
        task.Title = item.Title;
        task.Status = item.Status;
    }
}
```

**Explanation:** Updating parent/child graphs is where "just map the DTO onto the entity" becomes dangerous. You must define what missing children mean: unchanged, deleted, or omitted from this request? Senior reviewers look for explicit rules around add/update/delete, cascade behavior (Topic 58), and transaction boundaries (Topic 63).

---

## 159. Transactions, Idempotency Keys, and Multi-Step Writes

### Definition

`SaveChanges` is already transactional for one EF context. Explicit transactions are for multi-step workflows that must commit or fail as one unit. Idempotency keys protect clients from duplicate writes when they retry after timeouts.

### Use case 1: explicit transaction for a multi-step write

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);

var task = new WorkTask { Id = Guid.NewGuid(), ProjectId = projectId, Title = request.Title };
db.Tasks.Add(task);

db.ActivityEvents.Add(new ActivityEvent
{
    Id = Guid.NewGuid(),
    ProjectId = projectId,
    Message = $"Task created: {task.Title}"
});

await db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);
```

**Explanation:** A single `SaveChanges` would already wrap both inserts in a transaction, so this explicit transaction is only justified if the workflow has multiple saves or raw SQL mixed in. The interview signal is restraint: do not add manual transactions everywhere, but know exactly when atomicity matters (Topic 63).

### Use case 2: idempotency for retried POSTs

```csharp
public class IdempotencyRecord
{
    public required string Key { get; set; }
    public required string RequestHash { get; set; }
    public required string ResponseJson { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
}

var key = Request.Headers["Idempotency-Key"].ToString();
var existing = await db.IdempotencyRecords.FindAsync([key], ct);
if (existing is not null)
    return Content(existing.ResponseJson, "application/json");

// Perform the create inside the same transaction, then store the response by key.
```

**Explanation:** Networks fail after the server commits but before the client receives the response. Without idempotency, a retry can create two tasks, submit two payments, or send two emails. Senior CRUD work often means noticing where POST is not naturally idempotent and designing a key table with a unique constraint (Topics 57 and 109).

---

## 160. Optimistic Concurrency: Rowversion/Concurrency Tokens, ETags, 409 Conflict

### Definition

Optimistic concurrency detects lost updates without locking the row for the whole user think-time. The client reads a version, sends it back on update, and the server rejects the write if someone else saved a newer version first.

### Use case 1: EF concurrency token

```csharp
public class WorkTask
{
    public Guid Id { get; set; }
    public required string Title { get; set; }
    public byte[] RowVersion { get; set; } = [];
}

protected override void OnModelCreating(ModelBuilder b)
{
    b.Entity<WorkTask>()
        .Property(t => t.RowVersion)
        .IsRowVersion(); // SQL Server rowversion; use xmin or an app-managed token on Postgres
}
```

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    return Conflict(new ProblemDetails
    {
        Title = "The task was modified by another user.",
        Status = StatusCodes.Status409Conflict
    });
}
```

**Explanation:** This solves the classic lost update from Topic 109: Alice and Bob both edit, Bob saves, then Alice overwrites Bob unknowingly. EF adds the version to the `WHERE` clause of the `UPDATE`; zero affected rows means conflict. That is a `409`, not a `500`.

### Use case 2: ETags at the HTTP boundary

```csharp
[HttpGet("{taskId:guid}")]
public async Task<ActionResult<TaskDetailDto>> Get(Guid projectId, Guid taskId, CancellationToken ct)
{
    var task = await db.Tasks.AsNoTracking()
        .SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId, ct);
    if (task is null) return NotFound();

    Response.Headers.ETag = $"\"{Convert.ToBase64String(task.RowVersion)}\"";
    return Ok(task.ToDto());
}

[HttpPut("{taskId:guid}")]
public async Task<IActionResult> Replace(Guid projectId, Guid taskId, UpdateTaskRequest request, CancellationToken ct)
{
    var ifMatch = Request.Headers.IfMatch.ToString();
    if (string.IsNullOrWhiteSpace(ifMatch)) return StatusCode(428); // Precondition Required

    var task = await db.Tasks.SingleOrDefaultAsync(t => t.ProjectId == projectId && t.Id == taskId, ct);
    if (task is null) return NotFound();

    db.Entry(task).Property(t => t.RowVersion).OriginalValue =
        Convert.FromBase64String(ifMatch.Trim('"'));
    task.Title = request.Title;
    await db.SaveChangesAsync(ct);
    return NoContent();
}
```

**Explanation:** ETags make concurrency part of the API contract instead of a hidden database trick. The client says "update this only if it is still the version I read." Senior teams decide whether to use headers (`If-Match`) or body fields, but they do not ignore the lost-update problem on collaborative business data.

---

**Next:** [Part 25 - Advanced .NET CRUD for Production](25-advanced-dotnet-crud.md) - **Back to:** [Extension README](README.md)
