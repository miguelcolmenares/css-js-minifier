# Testing

Read this when you write or run tests, use the VS Code tasks, or build and watch. The test commands and the pre-commit rule are in [`AGENTS.md`](../../AGENTS.md).

**Important:** `run_task` in VS Code returns "success" when the task **starts**, not when it finishes. Long-running tasks (like `Test: Run All Tests`) need to be awaited via `get_task_output` or `terminal_last_command`. Do not assume success from the launch response alone.

## Task Execution Behavior (IMPORTANT)

**CRITICAL Understanding for Copilot:**

- **Completion signal:** A task is considered complete when `get_task_output` returns output containing the test results summary (e.g., "X passing") or an explicit exit code.
- **Test Execution Time:**
  - "Test: Run All Tests" takes 3-4 minutes to complete (52 comprehensive tests)
  - Other test suites take 20s-1.5 minutes depending on scope
- **Status Interpretation:**
  - ✅ "Task succeeded with no problems" = Task started successfully
  - ❌ "Task failed" = Task failed to start or crashed
  - 📊 To verify completion: Use `get_task_output` or wait for completion indicators

## Build & Watch

- **Development**: `npm run watch` (webpack watch mode)
- **Testing**: `npm run watch-tests` (TypeScript compilation watch)
- **Production**: `npm run package` (optimized webpack build)
- **Combined**: Use VS Code task `tasks: watch-tests` for both

## VS Code Tasks (Recommended Development Workflow)

The project includes optimized VS Code tasks for efficient development. Access via `Ctrl/Cmd + Shift + P` → "Tasks: Run Task":

### Testing Tasks

- **"Test: Run All Tests"** - Complete 52-test suite with compilation and linting (~2 min)
- **"Test: Configuration Suite Only"** - Configuration tests only (12 tests, ~20s)
- **"Test: CSS nth-child Suite Only"** - CSS encoding tests only (2 tests, ~7s)  
- **"Test: Keybinding Suite Only"** - Keyboard shortcut tests (2 tests, ~5s)
- **"Test: Main Functionality Suite Only"** - Core minification tests (25 tests, ~1.5min)
- **"Test: Specific Test by Name"** - Run individual test with prompt input
- **"Test: Compile and Build Only"** - Preparation without testing (~10s)
- **"Test: Quick Compile and Test"** - Fast TypeScript compilation (~3s)
- `Test: Internationalization (i18n) Suite Only` — translation consistency.

### Build & Watch Tasks  

- **"npm: watch"** - Webpack watch mode (default build task)
- **"npm: watch-tests"** - TypeScript watch for test files
- **"tasks: watch-tests"** - Combined extension + test watch mode

### Development Workflows

**Feature Development:**

1. Start: "tasks: watch-tests" (combined watch mode)
2. Test specific features: "Test: Configuration Suite Only"
3. Final validation: "Test: Run All Tests"

**Bug Fixing:**

1. Identify: "Test: Run All Tests"
2. Focus: "Test: CSS nth-child Suite Only" (for CSS issues)  
3. Target: "Test: Specific Test by Name" → enter test name
4. Verify: "Test: Run All Tests"

**Pre-commit:**

1. Build check: "Test: Compile and Build Only"
2. Full validation: "Test: Run All Tests" (ensure all tests passing). If the reported test count differs from 52, verify whether new tests were intentionally added or existing ones removed before treating the result as a failure.

## Testing Strategy

Tests use VS Code's extension testing framework with Mocha:

- **Fixtures**: `src/test/fixtures/` contains test CSS/JS files
- **Test pattern**: Load fixture → execute command → assert minified output matches expected
- **Cleanup**: Automatically removes generated `.min` files after tests
- **Multiple prefixes**: Tests all supported minification prefixes

## Testing & Debugging

- Test files expect specific minified output (hardcoded in test file)
- **Recommended**: Use VS Code tasks for efficient testing workflows
- **Quick testing**: Use "Test: Configuration Suite Only" or specific suite tasks
- **Full validation**: Use "Test: Run All Tests" before commits
- Use `npm run pretest` to compile, lint, and copy fixtures before testing
- Extension activates on `onSaveTextDocument` event for auto-minification feature
- Error handling shows user-friendly messages via `vscode.window.showErrorMessage`
