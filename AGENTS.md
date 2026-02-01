# Piranha.core Agent Guidelines

This document provides instructions for agents and developers working on the `piranha.core` repository.

## 1. Build and Test

### Build
- **Command:** `dotnet build`
- **Configuration:** The project targets `net8.0` and `net9.0`.

### Test
- **Framework:** `xunit`
- **Run All Tests:** `dotnet test` (This runs tests sequentially using `build/tests.runsettings`)
- **Run Single Test:** `dotnet test --filter "FullyQualifiedName~Namespace.ClassName.MethodName"`
  - *Example:* `dotnet test --filter "FullyQualifiedName~Piranha.Tests.App.Markdown"`
- **Integration Tests:** Must use SQLite. The test setup (see `BaseTests.cs`) automatically handles `piranha.tests.db`.
- **Coverage:** The project tracks code coverage (see `test.sh`).

### Linting
- **Command:** `dotnet format` (standard .NET formatting).
- **Checks:** `Directory.Build.props` may enforce certain rules. Ensure no warnings are introduced.

## 2. Code Style & Conventions

### Formatting
- **Indentation:** Use 4 spaces. No tabs.
- **Braces:** Prefer **Allman style** (braces on a new line) for classes, methods, and control structures.
  - *Note:* Some legacy files may use K&R. Respect the consistency of the file you are editing.
- **Namespaces:** Use **file-scoped namespaces** (e.g., `namespace Piranha.Models;`) for new files.
- **Lines:** Keep lines reasonable (aim for <120 characters).

### Naming
- **Classes/Methods/Properties:** PascalCase (e.g., `ContentRepository`, `GetPropertyValue`).
- **Variables/Parameters:** camelCase (e.g., `propertyName`, `instance`).
- **Interfaces:** Prefix with `I` (e.g., `IStorage`).
- **Async Methods:** Should not necessarily end with `Async` unless strictly required by the interface or pattern (observe existing `AppMethod` wrapper logic).

### Documentation
- **XML Comments:** Public classes and members **must** have XML documentation (`/// <summary>`).
- **Copyright Header:** All files must include the standard copyright header:
  ```csharp
  /*
   * Copyright (c) .NET Foundation and Contributors
   *
   * This software may be modified and distributed under the terms
   * of the MIT license. See the LICENSE file for details.
   *
   * https://github.com/piranhacms/piranha.core
   *
   */
  ```

### Structure
- **Imports:** Place `using` directives at the very top of the file, before the namespace.
- **Ordering:** Fields -> Constructors -> Properties -> Methods.

### Best Practices
- **Null Handling:** Use standard null checks. `Utils.cs` has examples of defensive coding.
- **Dependencies:** Do not add new package dependencies without explicit user approval.
- **Piranha Specifics:**
  - Piranha is a **framework**; do not add client-specific code to the core.
  - Piranha is **cross-platform**; avoid OS-specific dependencies.
  - Piranha is **lightweight**; avoid bloat.

## 3. Tooling Rules

- **Cursor/Copilot:** No specific rules files found (`.cursorrules`, `.github/copilot-instructions.md`). Follow the conventions herein.

## 4. Contributing Workflow (Ref: CONTRIBUTING.md)
- **Branching:** Never commit to `master`. Use feature branches.
- **Tests:** Add tests for new functionality. Integration tests run on SQLite.
