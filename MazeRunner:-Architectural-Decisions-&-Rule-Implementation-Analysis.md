## Executive Summary

This document analyzes the architectural decisions made in implementing the MazeRunner console application for the A-maze-ing API. Each design choice is mapped to specific API rules and justified based on technical requirements, maintainability, and extensibility concerns.

---

## Complete Rule-to-Code Mapping

### Authentication & Authorization Rules

**Rule**: *"The token mentioned in this card should be present in any requests you make to the /api routes. The header entry should be Authorization: XXXXXXX; More specifically, the HTTP header will read: Authorization: HTI Thanks You [????]"*

**Implementation**: `AmazeingClientAdapter.cs` constructor
```csharp
public AmazeingClientAdapter(HttpClient http, IConfiguration cfg)
{
    var token = cfg["Api:Token"] ?? string.Empty;
    if (!string.IsNullOrWhiteSpace(token))
        http.DefaultRequestHeaders.TryAddWithoutValidation("Authorization", $"HTI Thanks You {token}");
}
```

**Configuration Sources**:
- `appsettings.json`: `"Api": { "Token": "your-token" }`
- Environment: `MAZE_Api__Token=your-token`
- Validation: `Program.cs` warns if token is missing

---

### Player Management Rules

**Rule**: *"Register yourself and use 'forget' to delete yourself and start over"*

**Implementation**:
- **Registration**: `RegisterCommand.cs` → `IMazeService.RegisterAsync()`
- **Forget**: `ForgetCommand.cs` → `IMazeService.ForgetAsync()` + `IMapTracker.Reset()`
- **Player Info**: `PlayerCommand.cs` → `IMazeService.GetPlayerAsync()`

```csharp
// RegisterCommand.cs - Handles both prompted and parameter input
var name = parts.Length > 1
    ? string.Join(" ", parts.Skip(1))
    : AnsiConsole.Prompt(new TextPrompt<string>("name: "));

// ForgetCommand.cs - Confirmation and cleanup
if (!await AnsiConsole.ConfirmAsync("Forget all progress?", true, ct)) return true;
await api.ForgetAsync(ct);
map.Reset(); // Clear local tracking
```

---

### Maze Discovery Rules

**Rule**: *"You can obtain a list of available mazes: this is a static list. Even after you complete a maze, it will show up in this list - but you can't enter it again"*

**Implementation**: `ListCommand.cs` → `IMazeService.AllMazesAsync()`
```csharp
public async Task<bool> TryExecuteAsync(string[] parts, CancellationToken ct)
{
    Render.Mazes(await api.AllMazesAsync(ct));
    return true;
}

// Render.cs - Shows maze information
public static void Mazes(IEnumerable<MazeInfo> list)
{
    var table = new Table().Border(TableBorder.Rounded);
    table.AddColumn("Name");
    table.AddColumn("Potential rewards");
    table.AddColumn("Total tiles");
    foreach (var m in list)
        table.AddRow(m.Name, m.PotentialReward.ToString(), m.TotalTiles.ToString());
}
```

---

### Maze Entry Rules

**Rule**: *"You can only play a maze once: once you exit the maze you are not able to enter it again" and "You can only play one maze at a time"*

**Implementation**: `EnterCommand.cs` with error handling for 409 status
```csharp
try
{
    Render.Json(await api.EnterAsync(mazeName, ct));
    map.Enter(); // Initialize local map tracking
    Render.Map(map.RenderAscii());
}
catch (ApiException ex) when (errors.TryHandle("enter", ex))
{
    // Handles 409: "Already in a maze or already played this maze"
}

// ApiErrorHandler.cs - Specific error mapping
["enter"] = new Dictionary<int, string>
{
    [409] = "You are already in a maze or you have already played this maze.",
    [404] = "That maze does not exist. Use 'list' to see available mazes."
}
```

---

### Navigation Rules

**Rule**: *"There are four navigation options: ↑Up↑, →Right→, ↓Down↓ and ←Left←. There is no concept of rotation."*

**Implementation**: Direction Strategy Pattern with flexible input parsing

```csharp
// Each direction strategy handles multiple input formats
public class UpStrategy : IDirectionStrategy
{
    public Direction Value => Direction.Up;
    public bool MatchesToken(string t) => new[] { "u", "up", "↑" }.Contains(t, StringComparer.OrdinalIgnoreCase);
    public IEnumerable<string> Aliases => new[] { "u", "up", "↑" };
}

// MoveCommand.cs - Integrates parsing with API call
var key = parts[1];
Render.Json(await api.MoveAsync(parser.Parse(key), ct));
map.Move(key); // Update local tracking
Render.Map(map.RenderAscii());
```

**Rule**: *"The distance between tiles is constant" and "Navigation is guaranteed to be bi-directional"*

**Implementation**: `MapTracker.cs` coordinate system
```csharp
public void Move(string directionKey)
{
    var dir = Parse(directionKey);
    var delta = Delta(dir); // Constant distance: (±1,0) or (0,±1)
    var to = (from.x + delta.xDirection, from.y + delta.yDirection);

    // Bi-directional links
    fromNode.Links.Add(dir);
    toNode.Links.Add(Opposite(dir)); // Automatic reverse connection
}

private static (int xDirection, int yDirection) Delta(Direction direction)
{
    if (direction == Direction.Up) return (0, 1);
    if (direction == Direction.Right) return (1, 0);
    if (direction == Direction.Down) return (0, -1);
    return (-1, 0); // Left
}
```

---

### Reward System Rules

**Rule**: *"Once you walk into a tile, you will collect its reward, and that reward is now in your hand. You can hold multiple rewards in your hand. Rewards in your hand are not secure: if you exit the maze, any rewards in your hand are lost."*

**Implementation**: Server handles reward state, client displays via `StatusCommand.cs`
```csharp
// StatusCommand.cs - Shows current hand/bag state
public async Task<bool> TryExecuteAsync(string[] parts, CancellationToken ct)
{
    try
    {
        Render.Json(await api.PossibleActionsAsync(ct)); // Shows hand vs bag rewards
    }
    catch (ApiException ex) when (errors.TryHandle("status", ex)) { }
}
```

**Rule**: *"A maze has at least one score collection point. When you visit a score collection point you can perform the score collection action, which will move any rewards from your hand to your bag."*

**Implementation**: `CollectCommand.cs` → `IMazeService.CollectScoreAsync()`
```csharp
public async Task<bool> TryExecuteAsync(string[] parts, CancellationToken ct)
{
    try
    {
        Render.Json(await api.CollectScoreAsync(ct)); // Moves hand → bag
    }
    catch (ApiException ex) when (errors.TryHandle("collect", ex))
    {
        // Handles 403: "Not on a collection tile or hand is empty"
    }
}

// Error mapping in ApiErrorHandler.cs
["collect"] = new Dictionary<int, string>
{
    [403] = "Not on a collection tile or you have no points in hand.",
    [412] = "Enter a maze first."
}
```

---

### Exit Rules

**Rule**: *"A maze has at least one exit point. When you visit an exit point, you can decide whether to leave the maze or not."*

**Implementation**: `ExitCommand.cs` → `IMazeService.ExitMazeAsync()`
```csharp
public async Task<bool> TryExecuteAsync(string[] parts, CancellationToken ct)
{
    try
    {
        await api.ExitMazeAsync(ct);
        map.Reset(); // Clear local map when exiting
        Render.Info("exited");
    }
    catch (ApiException ex) when (errors.TryHandle("exit", ex))
    {
        // Handles 403: "Not on an exit tile"
    }
}
```

---

### State Feedback Rules

**Rule**: *"After each move action, the server will reply back what tiles are around you, and will let you know if you have visited this tile before or not, among other information."*

**Implementation**: All API responses displayed via `Render.Json()`
```csharp
// Every command shows full server response
public static void Json(object o)
{
    var json = JsonSerializer.Serialize(o, new JsonSerializerOptions { WriteIndented = true });
    var escaped = Markup.Escape(json);
    AnsiConsole.Write(new Panel(escaped).Header("State").Border(BoxBorder.Rounded).Expand());
}

// MoveCommand.cs example
Render.Json(await api.MoveAsync(parser.Parse(key), ct)); // Shows: current position, possible actions, scores, etc.
map.Move(key); // Update local visualization
Render.Map(map.RenderAscii()); // Show ASCII map
```

---

### Error Handling Rules

**Rule**: *Implicit requirement for handling various HTTP status codes (400, 404, 409, 412, 403) with meaningful user feedback*

**Implementation**: Two-layer error handling system

**Layer 1**: `ErrorBodyNormalizationHandler.cs` - Normalizes server responses
```csharp
protected override async Task<HttpResponseMessage> SendAsync(...)
{
    if (!LooksLikeJson(body)) {
        var problem = new { title = Friendly(path, status), status, detail = body };
        var json = JsonSerializer.Serialize(problem);
        var content = new StringContent(json, Encoding.UTF8, "application/json");
        // Return normalized JSON response
    }
}
```

**Layer 2**: `ApiErrorHandler.cs` - User-friendly display
```csharp
private readonly IReadOnlyDictionary<string, IReadOnlyDictionary<int, string>> _map =
    new Dictionary<string, IReadOnlyDictionary<int, string>>
    {
        ["move"] = new Dictionary<int, string> { [412] = "Enter a maze first." },
        ["enter"] = new Dictionary<int, string>
        {
            [400] = "Maze name is required.",
            [404] = "That maze does not exist. Use 'list' to see available mazes.",
            [409] = "You are already in a maze or you have already played this maze.",
            [412] = "You must register before entering a maze."
        }
        // ... complete mapping for all endpoints
    };
```

---

### Configuration Rules

**Rule**: *Implicit requirement for configurable API endpoint and authentication*

**Implementation**: Multi-source configuration in `Program.cs`
```csharp
builder.Configuration
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
    .AddEnvironmentVariables(prefix: "MAZE_");

// AmazeingClientAdapter.cs - Configuration usage
var baseUrl = cfg["Api:BaseUrl"] ?? "https://maze.kluster.htiprojects.nl/";
var token = cfg["Api:Token"] ?? string.Empty;
var timeout = int.TryParse(cfg["Api:TimeoutSeconds"], out var t) ? t : 30;
```

---

## Core Architectural Decision: Clean Architecture

**Decision**: Implement a three-layer Clean Architecture pattern

**Justification**: 
- **API Rule Impact**: Multiple rules require different concerns (UI commands, HTTP communication, business logic)
- **Why Clean Architecture**: Separates volatile concerns (UI, HTTP) from stable business rules (direction parsing, map tracking)
- **Benefits**: Testable, maintainable, framework-independent core logic

```
Presentation ──→ Application ──→ Infrastructure
(Commands)       (Interfaces)    (HTTP Client)
```

**Alternative Considered**: Single-file procedural approach
**Why Rejected**: Would violate Single Responsibility Principle and make testing difficult

---

## Decision 1: Strategy Pattern for Direction Parsing

### API Rule
> *There are four navigation options: ↑Up↑, →Right→, ↓Down↓ and ←Left←*

### Implementation Decision
**Pattern**: Strategy Pattern with individual direction classes
**Classes**: `UpStrategy`, `DownStrategy`, `LeftStrategy`, `RightStrategy`

```csharp
public interface IDirectionStrategy
{
    Direction Value { get; }
    bool MatchesToken(string token);
    IEnumerable<string> Aliases { get; }
}
```

### Why This Decision?

**1. Extensibility**: Easy to add new direction aliases or validation rules per direction
```csharp
// Easy to modify without affecting other directions
public class UpStrategy : IDirectionStrategy
{
    public bool MatchesToken(string t) => new[] { "u", "up", "↑", "north" }.Contains(t, StringComparer.OrdinalIgnoreCase);
}
```

**2. Open/Closed Principle**: Can add new directions without modifying existing code
**3. Single Responsibility**: Each strategy handles one direction's parsing logic

**Alternative Considered**: Single switch statement
```csharp
// REJECTED: Violates Open/Closed Principle
Direction Parse(string input) => input.ToLower() switch {
    "u" or "up" or "↑" => Direction.Up,
    "r" or "right" or "→" => Direction.Right,
    // ... more cases
};
```
**Why Rejected**: Any new alias requires modifying the central parser, harder to test individual direction logic

---

## Decision 2: Command Pattern for User Actions

### API Rules
> *Register yourself, Obtain a list of available mazes, Start navigating this maze, Move, CollectScore, ExitMaze*

### Implementation Decision
**Pattern**: Command Pattern with individual command classes
**Base Interface**: `IConsoleCommand`

```csharp
public interface IConsoleCommand
{
    IReadOnlyCollection<string> Names { get; }  // Multiple aliases per command
    string Usage { get; }                       // Help text
    Task<bool> TryExecuteAsync(string[] parts, CancellationToken ct);
}
```

### Why This Decision?

**1. API Rule Mapping**: Each API endpoint maps to exactly one command class
- `/api/player/register` → `RegisterCommand`
- `/api/mazes/all` → `ListCommand`
- `/api/mazes/enter` → `EnterCommand`
- `/api/maze/move` → `MoveCommand`

**2. Error Handling Isolation**: Each command handles its specific error scenarios
```csharp
// EnterCommand.cs - Handles maze entry specific errors
catch (ApiException ex) when (errors.TryHandle("enter", ex))
{
    // 400: Maze name required
    // 404: Maze not found  
    // 409: Already in maze
    // 412: Register first
}
```

**3. Command Discovery**: Automatic registration via dependency injection
```csharp
builder.Services.Scan(s => s
    .AddClasses(c => c.AssignableTo<IConsoleCommand>())
    .As<IConsoleCommand>());
```

**Alternative Considered**: Single router class with method dispatch
**Why Rejected**: Would create a monolithic class violating SRP, harder to test individual commands

---

## Decision 3: Adapter Pattern for HTTP Client

### API Rules
> *The token should be present in any requests... Authorization: HTI Thanks You [token]*
> *After each move action, the server will reply back what tiles are around you*

### Implementation Decision
**Pattern**: Adapter Pattern wrapping auto-generated client
**Class**: `AmazeingClientAdapter` implements `IMazeService`

```csharp
public sealed class AmazeingClientAdapter : IMazeService
{
    private readonly AmazeingClient _client;
    
    public AmazeingClientAdapter(HttpClient http, IConfiguration cfg)
    {
        // Configure authorization header
        if (!string.IsNullOrWhiteSpace(token))
            http.DefaultRequestHeaders.TryAddWithoutValidation("Authorization", $"HTI Thanks You {token}");
    }
}
```

### Why This Decision?

**1. Configuration Centralization**: All HTTP concerns in one place
- Authorization header setup
- Timeout configuration  
- Base URL management
- Error response normalization

**2. Error Message Mapping**: Converts HTTP status codes to user-friendly messages
```csharp
private static string Friendly(string action, int status) =>
    new Dictionary<string, Dictionary<int,string>>(StringComparer.OrdinalIgnoreCase)
    {
        ["enter"] = new() { 
            [404]="Maze not found.", 
            [409]="Already in or already played this maze.",
            [412]="Register first." 
        }
        // ... more mappings
    };
```

**3. Abstraction**: Business logic doesn't depend on HTTP implementation details

**Alternative Considered**: Direct usage of auto-generated client
**Why Rejected**: Would leak HTTP concerns into command classes, harder to test, no centralized error handling

---

## Decision 4: Custom Map Tracking System

### API Rules
> *The distance between tiles is constant*
> *Navigation is guaranteed to be bi-directional*
> *After each move action, the server will reply back what tiles are around you*

### Implementation Decision
**Pattern**: Custom coordinate-based tracking system
**Class**: `MapTracker` with coordinate dictionary

```csharp
private readonly Dictionary<(int x,int y), Node> _nodes = new();
private (int x,int y) _position;

public void Move(string directionKey)
{
    var dir = Parse(directionKey);
    var delta = Delta(dir);
    var to = (_position.x + delta.xDirection, _position.y + delta.yDirection);
    
    // Create bi-directional links
    fromNode.Links.Add(dir);
    toNode.Links.Add(Opposite(dir));
}
```

### Why This Decision?

**1. Rule Compliance**: Directly implements "bi-directional navigation" rule
- Automatically creates reverse connections
- Maintains consistent tile distances

**2. Memory Efficiency**: Only tracks visited tiles, not entire theoretical grid
```csharp
private Node Get((int x,int y) coordinates)
{
    if (_nodes.TryGetValue(coordinates, out var n)) return n;
    n = new Node();  // Create on-demand
    _nodes[coordinates] = n;
    return n;
}
```

**3. ASCII Visualization**: Supports rule requirement for spatial understanding
```csharp
public string RenderAscii()
{
    // Renders: S-o-@-o where S=start, @=current, o=visited, -=connection
}
```

**Alternative Considered**: 2D array with fixed dimensions
**Why Rejected**: Would waste memory for large sparse mazes, harder to handle unknown maze sizes

---

## Decision 5: Dependency Injection with Assembly Scanning

### Technical Requirement
Need automatic registration of commands and strategies without manual maintenance

### Implementation Decision
**Tool**: Scrutor library for assembly scanning
**Configuration**: Convention-based registration

```csharp
builder.Services.Scan(s => s
    .FromAssemblyOf<Program>()
    .AddClasses(c => c.AssignableTo<IConsoleCommand>())
        .As<IConsoleCommand>()
        .WithSingletonLifetime()
    .AddClasses(c => c.AssignableTo<IDirectionStrategy>())
        .AsImplementedInterfaces()
        .WithSingletonLifetime());
```

### Why This Decision?

**1. Zero Maintenance**: New commands automatically registered
- Add new command class → automatically available
- No manual registration required
- Compile-time safety

**2. Consistent Lifetime Management**: All similar components get same lifetime
- Commands: Singleton (stateless)
- Strategies: Singleton (immutable)
- Services: Singleton (configured once)

**3. Interface Segregation**: Each component type uses appropriate interface

**Alternative Considered**: Manual registration for each service
**Why Rejected**: Error-prone, requires maintenance when adding new commands

---

## Decision 6: Two-Level Error Handling Strategy

### API Rules
> *Various HTTP status codes with different meanings per endpoint*

### Implementation Decision
**Level 1**: HTTP response normalization (`ErrorBodyNormalizationHandler`)
**Level 2**: User-friendly error display (`ApiErrorHandler`)

```csharp
// Level 1: Normalize server responses to consistent JSON
protected override async Task<HttpResponseMessage> SendAsync(...)
{
    if (!LooksLikeJson(body)) {
        var problem = new { title = Friendly(path, status), status, detail = body };
        return new HttpResponseMessage { Content = new StringContent(JsonSerializer.Serialize(problem)) };
    }
}

// Level 2: Display user-friendly messages
public bool TryHandle(string action, ApiException ex)
{
    if (_map.TryGetValue(action, out var byStatus) && 
        byStatus.TryGetValue((int)ex.StatusCode, out var friendly)) {
        // Show formatted panel with friendly message
    }
}
```

### Why This Decision?

**1. Separation of Concerns**: 
- Level 1: Technical HTTP concerns
- Level 2: User experience concerns

**2. Centralized Mapping**: All error messages defined in one place per layer
```csharp
["enter"] = new Dictionary<int, string>
{
    [400] = "Maze name is required.",
    [404] = "That maze does not exist. Use 'list' to see available mazes.",
    [409] = "You are already in a maze or you have already played this maze.",
    [412] = "You must register before entering a maze."
}
```

**3. Graceful Degradation**: Application continues running after errors

**Alternative Considered**: Single try-catch with generic error messages
**Why Rejected**: Poor user experience, no guidance for resolving specific error conditions

---

## Decision 7: Configuration Flexibility

### Deployment Requirement
Support different environments (development, production) with different API endpoints and tokens

### Implementation Decision
**Pattern**: Multiple configuration sources with precedence
**Sources**: appsettings.json → Environment variables

```csharp
builder.Configuration
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
    .AddEnvironmentVariables(prefix: "MAZE_");
```

### Why This Decision?

**1. Environment-Specific Configuration**: 
- Development: Use appsettings.json
- Production: Use environment variables
- CI/CD: Override via environment variables

**2. Security**: Tokens not hardcoded in source control
```bash
# Production deployment
export MAZE_Api__Token="production-token"
export MAZE_Api__BaseUrl="https://prod.maze.api/"
```

**3. Configuration Validation**: Warns about missing required configuration
```csharp
static void ValidateAuth(IConfiguration cfg)
{
    var auth = cfg["Api:Authorization"];
    if (string.IsNullOrWhiteSpace(auth)) 
        AnsiConsole.MarkupLine("[yellow]Api:Authorization is missing...[/]");
}
```

**Alternative Considered**: Hardcoded configuration values
**Why Rejected**: Not suitable for different environments, security risk

---

## Decision 8: Rich Console UI with Spectre.Console

### User Experience Requirement
Provide clear, visually appealing feedback for complex maze navigation

### Implementation Decision
**Library**: Spectre.Console for rich terminal UI
**Components**: Panels, tables, formatted output

```csharp
public static void Map(string ascii)
{
    var text = new Text(ascii);
    AnsiConsole.Write(new Panel(text).Header("Maze").Border(BoxBorder.Rounded).Expand());
}

public static void Mazes(IEnumerable<MazeInfo> list)
{
    var table = new Table().Border(TableBorder.Rounded);
    table.AddColumn("Name");
    table.AddColumn("Potential rewards");
    foreach (var m in list)
        table.AddRow(m.Name, m.PotentialReward.ToString());
    AnsiConsole.Write(table);
}
```

### Why This Decision?

**1. User Experience**: Clear visual separation of different information types
- JSON responses in panels
- Maze lists in formatted tables
- Maps with visual borders
- Color-coded messages

**2. Error Communication**: Rich error display helps users understand problems
```csharp
var panel = new Panel($"[red]HTTP {(int)ex.StatusCode}[/] – {Markup.Escape(friendly)}\n\n{body}")
    .Header("API Error").Border(BoxBorder.Rounded).Expand();
```

**3. Professional Appearance**: Modern terminal UI expectations

**Alternative Considered**: Plain Console.WriteLine output
**Why Rejected**: Poor user experience, harder to distinguish different types of information

---

## Architecture Benefits Achieved

### 1. Testability
- **Commands**: Can mock `IMazeService` for unit testing
- **Direction Parsing**: Each strategy testable in isolation
- **Map Tracking**: Pure logic, no external dependencies

### 2. Maintainability
- **Single Responsibility**: Each class has one clear purpose
- **Dependency Inversion**: High-level policies don't depend on low-level details
- **Open/Closed**: Can extend without modifying existing code

### 3. Extensibility
- **New Commands**: Implement `IConsoleCommand`, automatically registered
- **New Directions**: Implement `IDirectionStrategy`, automatically available
- **Different APIs**: Implement `IMazeService` for other maze services
- **Alternative UIs**: Replace presentation layer entirely

### 4. Configuration Management
- **Environment Flexibility**: Works across development/staging/production
- **Security**: Sensitive data via environment variables
- **Validation**: Clear feedback for configuration issues

---

## Conclusion

Each architectural decision directly addresses specific API rules while maintaining clean separation of concerns. The strategy and command patterns provide extensibility, the adapter pattern isolates HTTP concerns, and the two-level error handling ensures robust user experience. The dependency injection setup eliminates maintenance overhead while the rich console UI provides professional user interaction.

This architecture successfully balances immediate requirements with long-term maintainability and extensibility goals.