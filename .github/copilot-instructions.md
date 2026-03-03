---
description: Workspace conventions for SocOps - a Blazor WebAssembly bingo game built with .NET 10
---

# SocOps Workspace Instructions

## ✅ Mandatory Development Checklist

Before committing **every** change:
- [ ] `dotnet build` passes with no errors
- [ ] `dotnet lint` runs cleanly (if configured)
- [ ] Code follows C# conventions (PascalCase, null safety)
- [ ] All public methods have XML doc comments
- [ ] No unused variables or imports
- [ ] Events are properly subscribed/unsubscribed

---

## Overview

**SocOps** is a Social Bingo game built with **Blazor WASM (.NET 10)**. Players find people matching questions, mark squares, and get 5 in a row. Component-based architecture with observable state pattern and custom CSS utilities.

---

## ⚡ Quick Start

```bash
cd SocOps
dotnet run      # Launches on http://localhost:5166
dotnet build    # Compile only
```

**Prerequisites**: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or higher

### Project Structure
```
SocOps/
├── Components/        # Reusable Blazor components
├── Pages/Home.razor   # Main page (composes components)
├── Services/          # BingoGameService (state), BingoLogicService (pure logic)
├── Models/            # GameState, BingoSquareData, BingoLine
├── Data/Questions.cs  # Static bingo questions
└── wwwroot/css/app.css  # Custom utility classes
```

---

## 🏗️ Architecture Patterns

**State Management**: `BingoGameService` (scoped) manages state with observable pattern
- Subscribe to `OnStateChanged` event in `OnInitializedAsync()`, unsubscribe in `Dispose()`
- localStorage persistence via `IJSRuntime`

**Component Pattern**: Presentational components with cascading parameters + EventCallback
- No direct service dependencies in presentational components
- Dynamic CSS classes composed via helper methods

**Service Pattern**: 
- `BingoGameService` → State management & persistence
- `BingoLogicService` → Pure static methods (board generation, win detection)
- Store & return new lists instead of mutating

---

## 📝 C# Coding Conventions

| Aspect | Convention | Example |
|--------|-----------|---------|
| **Namespaces** | Organized by responsibility | `SocOps.Services`, `SocOps.Models` |
| **Public Classes** | PascalCase | `BingoGameService`, `GameState` |
| **Properties** | PascalCase auto-properties | `public int Id { get; set; }` |
| **Private Fields** | camelCase with `_` prefix | `_jsRuntime`, `_random` |
| **Constants** | UPPER_SNAKE_CASE | `FREE_SPACE`, `STORAGE_KEY`, `BOARD_SIZE` |
| **Methods** | PascalCase, verb-based | `LoadGameStateAsync()`, `HandleSquareClick()` |
| **Events** | Null-coalescing invoke | `OnStateChanged?.Invoke()` |
| **XML Docs** | On all public members | `/// <summary>Starts a new game</summary>` |
| **Nullability** | Enabled project-wide | Use `?` for nullable, `!` for required |

---

## 🧪 Testing

**Current State**: No unit tests yet  
**Opportunity**: `BingoLogicService` is highly testable (static, pure functions)

**Recommended Approach**:
- Use **xUnit** for test framework
- Create `SocOps.Tests` project
- Test `BingoLogicService` first (pure logic, no dependencies)
- Mock `IJSRuntime` for service tests

---

## 🚀 Deployment

Auto-deploys to GitHub Pages on push to `main` via GitHub Actions.

---

## 📚 Key References

- **Styling**: [`.github/instructions/css-utilities.instructions.md`](.github/instructions/css-utilities.instructions.md)
- **Design**: [`.github/instructions/frontend-design.instructions.md`](.github/instructions/frontend-design.instructions.md)
- **Lab Guide**: [Lab Guide](../docs/step.html)

---

## 🆘 Common Issues

| Issue | Solution |
|-------|----------|
| Port 5166 already in use | Add `--urls http://localhost:5167` to `dotnet run` |
| localStorage not persisting | Check browser dev tools: Application > Local Storage |
| Event not firing | Verify component subscribes/unsubscribes in `OnInitializedAsync()`/`Dispose()` |
| CSS not applying | Verify class exists in `app.css`, run `dotnet build` |
| Build fails | Run `dotnet clean` then `dotnet build` |
