# [Project Name] — Overview

## What This Is

[One paragraph describing what the project is and what it is not. Be specific about
the boundaries: what it does, what it delegates to other systems, what it explicitly
does not do.]

## Architecture

[Describe the main layers or components and how they communicate. A diagram is optional
but a prose description is required. Include the key constraint that shapes everything
else — the thing that, if the AI doesn't understand it, will cause recurring mistakes.]

### [Layer or Component Name]

[What it does, what it is allowed to import, what it is not allowed to do.]

### [Layer or Component Name]

[What it does, what it is allowed to import, what it is not allowed to do.]

## Execution Workflow

[Describe how the system actually runs from start to finish. Not the code — the
observable behavior. What happens first? What triggers what? Where does data come in
and where does it go out?]

## Build and Test Workflow

```bash
# Build
[build command]

# Test
[test command]

# Lint
[lint command]
```

[Any constraints on build order, required environment, or setup steps.]

## Key Design Decisions

[List the two or three decisions that most strongly constrain how the system is built.
These are the decisions that, if revisited without context, would cause the most damage.]

1. [Decision and why it was made]
2. [Decision and why it was made]
