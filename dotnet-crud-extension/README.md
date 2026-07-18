# .NET CRUD Extension

This folder is an add-on to the root C#/.NET track. It does not edit the existing curriculum files, but it is designed to slot in after Part 23.

## Addendum Table of Contents

### [Part 24 - .NET CRUD APIs in Practice](24-dotnet-crud-apis.md)
151. RESTful CRUD Contracts: routes, status codes, request/response shape
152. DTOs, Mapping, and Mass Assignment Defense
153. List Endpoints: Pagination, Filtering, Sorting, and Search
154. Create Endpoints: Validation, 201 Created, Location headers
155. Update Endpoints: PUT vs PATCH, partial updates, idempotency
156. Delete Endpoints: hard delete, soft delete, restore, 204 vs 404
157. ProblemDetails and Centralized Error Mapping
158. EF Core CRUD Patterns: tracking, attach/update pitfalls, graph updates
159. Transactions, Idempotency Keys, and Multi-Step Writes
160. Optimistic Concurrency: rowversion/concurrency tokens, ETags, 409 Conflict

### [Part 25 - Advanced .NET CRUD for Production](25-advanced-dotnet-crud.md)
161. Resource-Based Authorization: owner/admin checks inside CRUD handlers
162. Query Performance for CRUD Screens: projections, indexes, N+1, keyset pagination
163. Audit Fields, Soft Delete, and Global Query Filters
164. Multi-Tenancy: tenant scoping, query filters, authorization, data leaks
165. Testing CRUD APIs: unit, integration, WebApplicationFactory, Testcontainers
166. Contract and Behavior Tests: OpenAPI, status codes, validation payloads
167. Observability: structured logs, correlation ids, OpenTelemetry traces/metrics
168. Deployment Workflow: Docker, appsettings, secrets, CI, migrations
169. Architecture Choices: controllers vs minimal APIs, services vs vertical slices, MediatR, repository vs DbContext
170. Capstone: build a production-grade Task Tracker API

## Suggested README Insert

If you later decide to update the root README, add these parts after Part 23 and change the topic count from 150 to 170. The updated .NET interview prep sentence should mention CRUD contracts, pagination/filtering, ProblemDetails, optimistic concurrency, idempotency, resource-based authorization, integration testing, and production migrations.

## Suggested Path

Read Part 24 after Part 23 if your target roles are backend, fullstack, or CRUD-heavy enterprise .NET roles. Read Part 25 when you want the senior-level review checklist: ownership rules, tenant scoping, test coverage, observability, deployment, and architecture trade-offs.
