# LandlordIQ

LandlordIQ is an AI-powered property management platform. The backend is .NET 8 running Clean Architecture. The frontend is a pnpm monorepo with apps (web, mobile), packages (hooks, api-client, types), and shared utilities.

## Repository Layout

```
landlordiqv1/
├── backend/
│   ├── src/
│   │   ├── Services/
│   │   │   └── PropertyService/
│   │   │       ├── LandlordIQ.PropertyService.Domain/
│   │   │       ├── LandlordIQ.PropertyService.Application/
│   │   │       ├── LandlordIQ.PropertyService.Infrastructure/
│   │   │       └── LandlordIQ.PropertyService.Api/
│   │   └── ...
│   └── LandlordIQ.sln
├── apps/
│   ├── web/
│   └── mobile/
├── packages/
│   ├── hooks/
│   ├── api-client/
│   └── types/
├── pnpm-workspace.yaml
└── CLAUDE.md
```

## Clean Architecture

All backend services follow strict 4-layer architecture with unidirectional dependencies:

```
Domain  (no dependencies)
  ↑
Application  (depends on Domain only)
  ↑
Infrastructure  (depends on Application)
  ↑
Api  (depends on Application, Infrastructure)
```

**Domain** contains entities, value objects, and domain logic. No external dependencies.

**Application** defines use cases, repository interfaces, and dto schemas. Depends only on Domain.

**Infrastructure** implements repositories and external integrations (databases, services, etc). Depends on Application.

**Api** exposes HTTP endpoints and dependency injection configuration. Depends on Application and Infrastructure.

Violations of this dependency flow are not permitted. Code review must catch cross-layer dependencies.

## Data Access

- **Dapper only**. No Entity Framework Core. No other ORMs.
- Raw SQL lives in Infrastructure layer within repository implementations.
- Repository interfaces are defined in Application layer.
- No database code outside Infrastructure.

Example structure:
```
Application/
  └── IPropertyRepository.cs  (interface)

Infrastructure/
  └── Repositories/
      └── PropertyRepository.cs  (Dapper queries)
```

## Error Handling

- Use `Result<T>` or discriminated union types for all failure paths.
- Do not throw exceptions for business logic failures or flow control.
- Exceptions are reserved for truly unexpected or fatal conditions (null reference, out of memory, etc).
- All service methods return `Result<T>` or equivalent to signal success/failure.

Example:
```csharp
public async Task<Result<PropertyDto>> GetPropertyAsync(int id)
{
    var property = await _repository.GetByIdAsync(id);
    if (property is null)
        return Result.Failure<PropertyDto>("Property not found");
    
    return Result.Success(PropertyDto.FromEntity(property));
}
```

## Testing

- **Test framework**: xUnit.
- **Database testing**: Testcontainers (real database in Docker), not mocks.
- **One test project per service**: `LandlordIQ.<ServiceName>.Tests`.
- Tests that interact with a database must spin up a real container; use fixtures for database setup.

Example test project layout:
```
LandlordIQ.PropertyService.Tests/
  ├── Integration/
  │   ├── Fixtures/
  │   │   └── PostgresFixture.cs
  │   └── Repositories/
  │       └── PropertyRepositoryTests.cs
  └── Unit/
      └── PropertyServiceTests.cs
```

## Adding a New Service

Every new service follows the same 4-project pattern. Example for a new `TenantService`:

1. Create four project folders under `src/Services/TenantService/`:
   - `LandlordIQ.TenantService.Domain/`
   - `LandlordIQ.TenantService.Application/`
   - `LandlordIQ.TenantService.Infrastructure/`
   - `LandlordIQ.TenantService.Api/`

2. Add all four projects to `LandlordIQ.sln`.

3. Set project dependencies:
   - Application → references Domain
   - Infrastructure → references Application
   - Api → references Application, Infrastructure

4. Create a companion test project `LandlordIQ.TenantService.Tests/`.

This pattern is mandatory. No exceptions.

## Frontend Monorepo

pnpm manages the workspace across apps and packages.

- **apps/web**: React/TypeScript web application.
- **apps/mobile**: React Native mobile application.
- **packages/hooks**: Shared React hooks.
- **packages/api-client**: Typed API client generated from backend schemas.
- **packages/types**: Shared TypeScript interfaces.

All frontend packages follow the same version bump and release cycle via pnpm-workspace.yaml.
