# CLAUDE.md - TodoApi Project Documentation

## Project Overview

**TodoApi** is an ASP.NET Core 5.0 Web API application that provides a RESTful API for managing Todo items. The application follows standard ASP.NET Core conventions and uses Entity Framework Core with an in-memory database for data persistence.

### Technology Stack
- **Framework**: ASP.NET Core 5.0
- **Language**: C# (.NET 5.0)
- **ORM**: Entity Framework Core 5.0.4
- **Database**: In-Memory Database (development)
- **Container Support**: Docker with Linux containers
- **API Documentation**: Swagger/Swashbuckle

---

## Codebase Structure

```
TodoApi/
├── TodoApi.sln                 # Solution file
├── .gitignore                  # Git ignore rules
├── .gitattributes             # Git attributes
├── .dockerignore              # Docker ignore rules
└── TodoApi/                   # Main project directory
    ├── TodoApi.csproj         # Project file with dependencies
    ├── Program.cs             # Application entry point
    ├── Startup.cs             # Service and middleware configuration
    ├── Dockerfile             # Multi-stage Docker build configuration
    ├── Controllers/           # API Controllers
    │   ├── TodoItemsController.cs    # Todo items CRUD endpoints
    │   └── WeatherForecastController.cs  # Sample controller
    ├── Models/                # Data models and DbContext
    │   ├── TodoItem.cs        # Todo item entity
    │   └── TodoContext.cs     # EF Core database context
    ├── Properties/
    │   └── launchSettings.json  # Launch profiles (IIS, Kestrel, Docker)
    ├── appsettings.json       # Application configuration
    ├── appsettings.Development.json  # Development-specific settings
    └── WeatherForecast.cs     # Sample model
```

---

## Architecture and Patterns

### 1. **ASP.NET Core Web API Pattern**
- Standard Web API project template
- RESTful API design
- Controller-based routing
- Dependency injection for services

### 2. **Repository Pattern via Entity Framework Core**
- `TodoContext` serves as the data access layer
- DbContext injected into controllers via DI
- In-memory database for simplified development/testing

### 3. **Dependency Injection**
- Configured in `Startup.ConfigureServices()`
- DbContext registered as scoped service
- Controllers automatically injected with dependencies

---

## Key Components

### Models (`TodoApi/Models/`)

#### TodoItem.cs (Lines 8-14)
```csharp
public class TodoItem
{
    public long Id { get; set; }
    public string Name { get; set; }
    public bool IsComplete { get; set; }
    public string Secret { get; set; }
}
```
- **Id**: Primary key (auto-generated)
- **Name**: Todo item description
- **IsComplete**: Completion status
- **Secret**: Internal field (should not be exposed in API responses)

#### TodoContext.cs (Lines 9-17)
```csharp
public class TodoContext : DbContext
{
    public TodoContext(DbContextOptions<TodoContext> options)
        : base(options)
    {
    }

    public DbSet<TodoItem> TodoItems { get; set; }
}
```
- Entity Framework Core database context
- Manages `TodoItem` entities
- Configured for in-memory database in Startup.cs:24

### Controllers (`TodoApi/Controllers/`)

#### TodoItemsController.cs (Lines 12-106)
**Route**: `api/[TodoItems]` (Note: This appears to be incorrectly configured)

**CRUD Endpoints**:
- `GET /api/TodoItems` - Get all todo items (Line 25)
- `GET /api/TodoItems/{id}` - Get specific todo item (Line 32)
- `POST /api/TodoItems` - Create new todo item (Line 78)
- `PUT /api/TodoItems/{id}` - Update existing todo item (Line 47)
- `DELETE /api/TodoItems/{id}` - Delete todo item (Line 88)

**Key Implementation Details**:
- All methods are async (use `async Task`)
- Uses Entity Framework Core async methods (`.ToListAsync()`, `.FindAsync()`, etc.)
- Proper HTTP status codes (NotFound, BadRequest, NoContent, CreatedAtAction)
- Includes concurrency exception handling in PUT method

---

## API Endpoints

### Base URL
- **Development (Kestrel)**: `https://localhost:5001` or `http://localhost:5000`
- **Development (IIS Express)**: `http://localhost:63153` (SSL: `https://localhost:44395`)

### Available Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | `/api/TodoItems` | Retrieve all todo items | None | `200 OK` with array of TodoItem |
| GET | `/api/TodoItems/{id}` | Retrieve specific todo item | None | `200 OK` with TodoItem or `404 Not Found` |
| POST | `/api/TodoItems` | Create new todo item | TodoItem JSON | `201 Created` with TodoItem |
| PUT | `/api/TodoItems/{id}` | Update existing todo item | TodoItem JSON | `204 No Content`, `400 Bad Request`, or `404 Not Found` |
| DELETE | `/api/TodoItems/{id}` | Delete todo item | None | `204 No Content` or `404 Not Found` |

### Example Request/Response

**POST /api/TodoItems**
```json
{
  "name": "Complete documentation",
  "isComplete": false
}
```

Response: `201 Created`
```json
{
  "id": 1,
  "name": "Complete documentation",
  "isComplete": false,
  "secret": null
}
```

---

## Configuration and Startup

### Program.cs (Lines 14-24)
- Standard ASP.NET Core entry point
- Uses default host builder configuration
- Delegates to `Startup` class for service configuration

### Startup.cs

#### ConfigureServices (Lines 21-27)
- Registers `TodoContext` with in-memory database named "TodoList"
- Adds controller support
- **Note**: Swagger is referenced in .csproj but not configured in Startup

#### Configure (Lines 30-48)
Middleware pipeline:
1. Developer exception page (development only)
2. HTTPS redirection
3. Routing
4. Authorization
5. Endpoint mapping (controllers)

---

## Database and Data Access

### Current Configuration
- **Type**: In-Memory Database
- **Name**: "TodoList"
- **Provider**: Microsoft.EntityFrameworkCore.InMemory

### Database Lifecycle
- Database is created when application starts
- Data is ephemeral (lost on application restart)
- No migrations needed for in-memory database

### Switching to SQL Server
The project includes `Microsoft.EntityFrameworkCore.SqlServer` package. To switch:
1. Update connection string in `appsettings.json`
2. Modify `Startup.cs:23-24` to use `UseSqlServer()` instead of `UseInMemoryDatabase()`
3. Create and apply migrations

---

## Docker Support

### Dockerfile (Multi-stage Build)
1. **Base Stage**: ASP.NET Core 5.0 runtime, exposes ports 80/443
2. **Build Stage**: SDK 5.0, restores packages and builds project
3. **Publish Stage**: Publishes release build
4. **Final Stage**: Copies published output to runtime image

### Build and Run
```bash
docker build -t todoapi .
docker run -p 8080:80 todoapi
```

### Launch Profile
Docker launch profile configured in `launchSettings.json:30-36`
- Launches browser to `/api/TodoItems`
- Publishes all ports
- Uses SSL

---

## Development Workflows

### Local Development

#### Using .NET CLI
```bash
# Restore dependencies
dotnet restore

# Build project
dotnet build

# Run application
dotnet run --project TodoApi/TodoApi.csproj

# Run with watch (auto-reload)
dotnet watch run --project TodoApi/TodoApi.csproj
```

#### Using Visual Studio
- Open `TodoApi.sln`
- Select launch profile (IIS Express, TodoApi, or Docker)
- Press F5 to debug or Ctrl+F5 to run without debugging

### Testing the API

#### Using curl
```bash
# Get all items
curl https://localhost:5001/api/TodoItems

# Get specific item
curl https://localhost:5001/api/TodoItems/1

# Create item
curl -X POST https://localhost:5001/api/TodoItems \
  -H "Content-Type: application/json" \
  -d '{"name":"Test item","isComplete":false}'

# Update item
curl -X PUT https://localhost:5001/api/TodoItems/1 \
  -H "Content-Type: application/json" \
  -d '{"id":1,"name":"Updated item","isComplete":true}'

# Delete item
curl -X DELETE https://localhost:5001/api/TodoItems/1
```

---

## Coding Conventions and Best Practices

### C# Conventions (Observed in Codebase)

1. **Naming Conventions**
   - PascalCase for class names, properties, and methods
   - camelCase for parameters and local variables
   - Private fields prefixed with underscore (e.g., `_context`)

2. **Async/Await**
   - All I/O operations use async/await
   - Method names suffixed with async return type (e.g., `GetTodoItems()` returns `Task<ActionResult<IEnumerable<TodoItem>>>`)

3. **Namespace Organization**
   - Root namespace: `TodoApi`
   - Sub-namespaces: `TodoApi.Models`, `TodoApi.Controllers`

4. **File Organization**
   - One class per file
   - File name matches class name

### API Controller Patterns

1. **Routing**
   - Use attribute routing: `[Route("api/[controller]")]`
   - **Current Issue**: Line 12 uses `[Route("api/[TodoItems]")]` which is incorrect - should be `[Route("api/[controller]")]`

2. **Action Methods**
   - Explicit HTTP verb attributes (`[HttpGet]`, `[HttpPost]`, etc.)
   - Async methods for database operations
   - Proper return types (`ActionResult<T>`)

3. **Status Codes**
   - Return appropriate HTTP status codes
   - Use helper methods: `Ok()`, `NotFound()`, `BadRequest()`, `NoContent()`, `CreatedAtAction()`

4. **Error Handling**
   - Try-catch for database concurrency exceptions
   - Return 404 for missing resources
   - Return 400 for invalid input

---

## Key Conventions for AI Assistants

### 1. **Security Considerations**

#### Current Security Issue: Secret Field Exposure
The `TodoItem` model contains a `Secret` field (TodoItem.cs:13) that is currently exposed in API responses. When modifying the API:

**DO**:
- Create a DTO (Data Transfer Object) to exclude the `Secret` field from API responses
- Use AutoMapper or manual mapping between `TodoItem` and DTO
- Only expose necessary fields in API responses

**Example DTO Pattern**:
```csharp
public class TodoItemDTO
{
    public long Id { get; set; }
    public string Name { get; set; }
    public bool IsComplete { get; set; }
}
```

#### Other Security Best Practices
- Validate input data
- Use model binding with validation attributes
- Protect against overposting attacks (use DTOs)
- Implement authentication/authorization when needed

### 2. **Code Modifications**

**ALWAYS**:
- Read files before editing them
- Preserve existing coding style and conventions
- Use async/await for I/O operations
- Include XML documentation comments for public APIs
- Follow RESTful API conventions

**AVOID**:
- Breaking changes to existing endpoints
- Removing error handling
- Changing HTTP status code semantics
- Adding unnecessary dependencies
- Over-engineering solutions

### 3. **Database Changes**

When modifying the data model:
1. Update the entity class in `Models/`
2. If using SQL Server, create a migration: `dotnet ef migrations add <MigrationName>`
3. Update affected controller methods
4. Update API documentation in this file

### 4. **Adding New Endpoints**

Template for new controller actions:
```csharp
// GET: api/TodoItems/action
[HttpGet("action")]
public async Task<ActionResult<ReturnType>> ActionName()
{
    // Implementation
    var result = await _context.TodoItems.ToListAsync();

    if (result == null)
    {
        return NotFound();
    }

    return result;
}
```

### 5. **Testing Changes**

Before committing changes:
1. Ensure the project builds: `dotnet build`
2. Test affected endpoints manually or with automated tests
3. Verify no breaking changes to existing API contracts
4. Check that error handling works correctly

### 6. **Known Issues to Fix**

1. **Controller Route Attribute** (TodoItemsController.cs:12)
   - Current: `[Route("api/[TodoItems]")]`
   - Should be: `[Route("api/[controller]")]`
   - Impact: May cause routing issues

2. **Missing Swagger/OpenAPI Configuration**
   - Package is referenced but not configured in Startup
   - Should add Swagger middleware to `ConfigureServices` and `Configure`

3. **Secret Field Exposure**
   - As mentioned above, implement DTOs to prevent exposing internal fields

4. **Missing Data Validation**
   - Add validation attributes to models (e.g., `[Required]`, `[MaxLength]`)
   - Enable model validation in controllers

5. **No Authentication/Authorization**
   - Consider adding if the API will be publicly accessible
   - Use ASP.NET Core Identity or JWT tokens

### 7. **Configuration Management**

- Use `appsettings.json` for non-sensitive configuration
- Use User Secrets for development secrets: Configured with ID `5349dd88-2bd4-4f68-9a02-370f2b78777b`
- Use environment variables for production secrets
- Access configuration via `IConfiguration` dependency injection

### 8. **Logging**

Current logging configuration (appsettings.json:2-7):
- Default level: Information
- Microsoft framework: Warning
- Hosting lifetime: Information

To add logging to controllers:
```csharp
private readonly ILogger<TodoItemsController> _logger;

public TodoItemsController(TodoContext context, ILogger<TodoItemsController> logger)
{
    _context = context;
    _logger = logger;
}
```

---

## Dependency Management

### NuGet Packages (TodoApi.csproj:9-19)

| Package | Version | Purpose |
|---------|---------|---------|
| Microsoft.EntityFrameworkCore.InMemory | 5.0.4 | In-memory database provider |
| Microsoft.EntityFrameworkCore.SqlServer | 5.0.4 | SQL Server database provider |
| Microsoft.EntityFrameworkCore.Tools | 5.0.4 | EF Core tools (migrations, etc.) |
| Microsoft.VisualStudio.Azure.Containers.Tools.Targets | 1.10.13 | Docker support in Visual Studio |
| Microsoft.VisualStudio.Web.CodeGeneration.Design | 5.0.2 | Scaffolding tools |
| Swashbuckle.AspNetCore | 5.6.3 | Swagger/OpenAPI documentation |

### Adding New Packages
```bash
dotnet add package <PackageName> --version <Version>
```

---

## Git Workflow

### Current Branch Strategy
- Working branch: `claude/add-claude-documentation-6jByg`
- All changes should be committed to this branch

### Commit Guidelines
1. Use clear, descriptive commit messages
2. Reference issue numbers when applicable
3. Keep commits focused and atomic
4. Test before committing

### Pushing Changes
```bash
git add .
git commit -m "Descriptive message"
git push -u origin claude/add-claude-documentation-6jByg
```

---

## Environment Variables

### ASPNETCORE_ENVIRONMENT
- **Development**: Enables developer exception page, detailed errors
- **Production**: Optimized for performance, generic error messages

Set in `launchSettings.json` or via environment:
```bash
export ASPNETCORE_ENVIRONMENT=Development
dotnet run
```

---

## Quick Reference

### Common Commands

```bash
# Build
dotnet build

# Run
dotnet run --project TodoApi/TodoApi.csproj

# Watch mode (auto-reload)
dotnet watch run --project TodoApi/TodoApi.csproj

# Create migration (if using SQL Server)
dotnet ef migrations add MigrationName --project TodoApi

# Update database
dotnet ef database update --project TodoApi

# List migrations
dotnet ef migrations list --project TodoApi
```

### Project File Paths
- Solution: `/TodoApi.sln`
- Project: `/TodoApi/TodoApi.csproj`
- Main Controller: `/TodoApi/Controllers/TodoItemsController.cs`
- Models: `/TodoApi/Models/`
- Startup: `/TodoApi/Startup.cs`

---

## AI Assistant Guidelines Summary

When working with this codebase:

1. **Always read files before modifying** - Understand the current implementation
2. **Follow existing patterns** - Match the coding style and architecture
3. **Use async/await** - All I/O operations should be asynchronous
4. **Implement DTOs** - Don't expose internal fields like `Secret`
5. **Validate input** - Add appropriate validation attributes
6. **Handle errors properly** - Return appropriate HTTP status codes
7. **Test endpoints** - Verify changes work as expected
8. **Document changes** - Update this CLAUDE.md file when making significant changes
9. **Security first** - Consider security implications of all changes
10. **Keep it simple** - Don't over-engineer solutions

---

## Additional Resources

- [ASP.NET Core Documentation](https://docs.microsoft.com/aspnet/core)
- [Entity Framework Core Documentation](https://docs.microsoft.com/ef/core)
- [RESTful API Best Practices](https://docs.microsoft.com/azure/architecture/best-practices/api-design)
- [C# Coding Conventions](https://docs.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions)

---

**Last Updated**: 2026-02-01
**Document Version**: 1.0
**Generated for**: Claude AI Assistant
