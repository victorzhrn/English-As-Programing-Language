# Feature Documentation Guide

## Purpose
Each feature gets documented in a `[feature-name].md` file that serves as a navigation aid for AI assistants and engineers. Think of it as a map, not a manual.

## Template Structure

```markdown
# [Feature Name]

## User Flow
[How users experience this feature - their journey through the UI]

​```mermaid
graph TD
    A[User Action] --> B{Decision Point}
    B -->|Option 1| C[Screen/State]
    B -->|Option 2| D[Different Path]
    C --> E[Success State]
    D --> F[Alternative Outcome]
​```

## Entry Points
- UI: [User-facing triggers]
- Code: [Primary execution functions]  
- System: [Background triggers, if any]

## File Map
[Path]                          # [Core responsibility]

## Data Flow
[How data transforms through the system]

​```mermaid
graph LR
    Input[User Input] --> Process[Processing]
    Process --> Store[(Storage)]
    Store --> Transform[Transform]
    Transform --> Output[UI Update]
    
    Process -.->|Async| Cache[(Cache)]
    Cache -.-> Transform
​```

## Key Patterns
- [Non-obvious patterns specific to this feature]

## State & Storage
- Runtime: [Where live state exists]
- Persistent: [Long-term storage]

## Modification Points
[Common changes and where to make them]
Task → Location
```

## Section Philosophy

### User Flow
Show the user's journey, including decision points, error states, and parallel paths. Focus on what the user sees and does, not implementation details. Include both happy and unhappy paths when relevant.

### Entry Points  
List all ways this feature can be triggered. Think broadly: user actions, API calls, system events, timers, notifications.

### File Map
Only include files containing feature-specific logic. Omit generic utilities, protocols, or extensions unless they're feature-critical. One line per file with its primary responsibility.

### Data Flow
Visualize how information moves and transforms. Show parallel processing with dotted lines, caches, and side effects. Include failure paths if they affect data flow significantly.

### Key Patterns
Document what's surprising or non-standard:
- Coordinate system transformations
- Magic numbers and their reasoning
- Unusual architectural decisions
- Performance trade-offs
- Critical thresholds

### State & Storage
Where data lives at different lifecycle stages. Include ownership patterns if non-obvious.

### Modification Points
Frame as task → location. Focus on the 4-6 most likely changes. Be specific enough to be useful, general enough to remain valid.

## Mermaid Best Practices

### Keep Diagrams Simple
- Maximum 10 nodes per diagram
- Use subgraphs only when necessary
- Label edges only when the relationship isn't obvious

### Node Naming
```mermaid
graph LR
    UserAction[Tap FAB]         %% User actions
    Process(Process Video)       %% Processing steps  
    Store[(Session Store)]       %% Storage/Database
    Decision{Has Permission?}    %% Decision points
    State[[App State]]          %% Runtime state
```

### Show Non-Linearity
- Solid lines → Primary flow
- Dotted lines `-.->` Async or optional flows
- Double lines `==>` Critical path

## Quality Principles

### Conciseness Over Completeness
Aim for 50-80 lines total. If you need more, the feature might need splitting.

### Navigation Over Explanation
Answer "where?" not "how?" - Code explains itself, documentation shows where to look.

### Currency Over History
Document what is, not what was or what will be. Use version control for history, issues for future.

### Patterns Over Implementations
Document decisions and patterns, not code structure. Patterns survive refactoring, code doesn't.

## Anti-Patterns to Avoid

- **Code snippets**: Zero tolerance. Not even one line.
- **How it works**: That's what reading code is for
- **Standard patterns**: Don't document what any Swift developer knows
- **UI descriptions**: SwiftUI previews show this better
- **TODO items**: Use your issue tracker
- **Historical rationale**: Create separate `[feature-name]-decisions.md` if needed

## Maintenance Triggers

Update feature documentation when:
- Entry points change
- Data flow fundamentally changes
- New patterns introduced
- Storage mechanism changes

Don't update for:
- Bug fixes
- Refactoring that maintains patterns
- Performance optimizations
- UI styling changes

## Validation Checklist

- [ ] Diagrams readable at a glance
- [ ] Entry points complete
- [ ] File map contains only feature files
- [ ] Data flow shows transformations, not steps
- [ ] Patterns are feature-specific
- [ ] Modification points are task-oriented
- [ ] No code, no explanations of how
- [ ] Under 80 lines

## Example: Complete Feature Documentation

```markdown
# User Authentication

## User Flow
​```mermaid
graph TD
    Start[App Launch] --> Check{Logged In?}
    Check -->|Yes| Home[Home Screen]
    Check -->|No| Login[Login Screen]
    Login --> Auth{Valid?}
    Auth -->|Yes| Home
    Auth -->|No| Error[Show Error]
    Error --> Login
​```

## Entry Points
- UI: LoginView "Sign In" button
- Code: AuthManager.authenticate()
- System: TokenRefresh.backgroundTask

## File Map
AuthManager.swift               # Token management, validation
Views/LoginView.swift          # UI and form validation
Keychain/TokenStorage.swift    # Secure token persistence

## Data Flow
​```mermaid
graph LR
    Creds[Credentials] --> API[Auth API]
    API --> Token[JWT Token]
    Token --> KS[(Keychain)]
    Token --> MS[Memory Store]
    MS --> Headers[API Headers]
​```

## Key Patterns
- Tokens refresh 5 min before expiry
- Biometric fallback to password
- Max 3 retry attempts before lockout

## State & Storage  
- Runtime: AuthManager.currentUser @Published
- Persistent: Keychain (tokens), UserDefaults (username only)

## Modification Points
Add OAuth provider → AuthManager.authenticate()
Change token storage → TokenStorage.swift
Adjust retry logic → AuthManager.retryPolicy
Custom error handling → LoginView.handleError()
```

---

*Remember: The best documentation enables action without requiring understanding. Show where, not how.*