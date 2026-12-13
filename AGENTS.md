# Swift Code Style Guidelines

## Verify Build
- You must build with `xcodebuild` on `Example/Example.xcworkspace` with scheme `Example` and target `Mac Catalyst`.
- You must use `xcbeautify` to save your context and tokens.

## Core Style
- **Indentation**: 4 spaces
- **Braces**: Opening brace on same line
- **Spacing**: Single space around operators and commas
- **Naming**: PascalCase for types, camelCase for properties/methods

## File Organization
- Logical directory grouping
- PascalCase files for types, `+` for extensions
- Modular design with extensions

## Modern Swift Features
- **@Observable macro**: Replace `ObservableObject`/`@Published`
- **Swift concurrency**: `async/await`, `Task`, `actor`, `@MainActor`
- **Result builders**: Declarative APIs
- **Property wrappers**: Use line breaks for long declarations
- **Opaque types**: `some` for protocol returns

## Code Structure
- Early returns to reduce nesting
- Guard statements for optional unwrapping
- Single responsibility per type/extension
- Value types over reference types

## Error Handling
- `Result` enum for typed errors
- `throws`/`try` for propagation
- Optional chaining with `guard let`/`if let`
- Typed error definitions

## Architecture
- Avoid using protocol-oriented design unless necessary
- Dependency injection over singletons
- Composition over inheritance
- Factory/Repository patterns

## Debug Assertions
- Use `assert()` for development-time invariant checking
- Use `assertionFailure()` for unreachable code paths
- Assertions removed in release builds for performance
- Precondition checking with `precondition()` for fatal errors

## Memory Management
- `weak` references for cycles
- `unowned` when guaranteed non-nil
- Capture lists in closures
- `deinit` for cleanup

## Git 分支与推送 / Git branches and pushes

- 日常开发默认在 `dev`；开始前核对当前分支及远端状态。用 Jujutsu 时，使用 `dev` 书签及该项目既有的 JJ 同步流程。
- 日常改动通过项目要求的检查后，仅提交本任务范围内的文件，默认推送到项目自有远端的 `dev`，无需逐次确认；不推其他人的改动、不强推。
- `main`（尚用 `master` 的项目则为 `master`）是正式发布分支。到正式打包或发布时，才由用户决定是否将对应版本合入并推送；打包请求本身不等于推送、部署或发布授权。保留现有 CI、签名、发布和上游边界。
