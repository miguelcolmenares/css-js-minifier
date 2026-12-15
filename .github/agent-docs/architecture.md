# Architecture and extension patterns

Read this when you change the code structure, a command, a setting or the file validation. The shape of the project is in [`AGENTS.md`](../../AGENTS.md).

## Project Overview

This is a VS Code extension that minifies CSS and JavaScript files. Both CSS and JavaScript minification are performed locally using Rust-based libraries: CSS uses LightningCSS and JavaScript uses oxc-minify. No network or API dependencies are required. The extension provides commands, context menu options, keyboard shortcuts, and auto-minification on save.

## Architecture & Key Components

### Core Extension Structure (DDD/SRP Architecture)

- **`src/extension.ts`**: Clean entry point (81 lines) - handles activation, command registration, and configuration
- **`src/commands/`**: Command handlers for VS Code integration
  - `minifyCommand.ts`: Unified command logic with processDocument() core function
  - `index.ts`: Command exports with comprehensive documentation
- **`src/services/`**: Business logic and orchestration
  - `minificationService.ts`: Facade/orchestrator that routes to appropriate strategy
  - `fileService.ts`: File system operations and filename utilities
  - `strategies/`: Minification strategy implementations
    - `localCssMinifier.ts`: Local CSS minification using LightningCSS
    - `localJsMinifier.ts`: Local JS minification using oxc-minify
    - `index.ts`: Strategy exports
  - `index.ts`: Service exports with module documentation
- **`src/lib/`**: Shared constants and utilities (DDD infrastructure layer)
  - `constants.ts`: Centralized configuration (file size constants)
  - `helpers.ts`: Utility functions (formatBytes, calculateStats)
  - `index.ts`: Library exports
- **`src/types/`**: Type definitions (DDD domain layer)
  - `minification.ts`: MinificationStats, MinificationResult
  - `index.ts`: Type exports
- **`src/utils/`**: Reusable validation and utility functions
  - `validators.ts`: File type and content validation with user feedback
  - `l10nHelper.ts`: Internationalization helper
  - `index.ts`: Utility exports with module documentation
- **Two primary commands**: `extension.minify` (in-place) and `extension.minifyInNewFile` (creates `.min` files)
- **File handling**: Supports both active editor and explorer context actions

### Command Registration Pattern (Modular)

Commands are registered in `activate()` using imported handlers:

```typescript
// Clean registration with imported handlers
const minifyCommandDisposable = vscode.commands.registerCommand("extension.minify", minifyCommand);
const minifyInNewFileCommandDisposable = vscode.commands.registerCommand("extension.minifyInNewFile", minifyInNewFileCommand);

// Command handlers follow this pattern in commands/minifyCommand.ts:
async function processDocument(document: vscode.TextDocument, options: MinifyOptions = {}) {
  // 1. Validate file type and content (utils/validators.ts)
  // 2. Call minification service (services/minificationService.ts)
  // 3. Save result using file service (services/fileService.ts)
}
```

### Modular Architecture Benefits

- **Single Responsibility**: Each module has one clear purpose
- **Separation of Concerns**: Types, constants, strategies are isolated
- **Code Reusability**: No duplicate validation or API logic
- **Enhanced Testability**: Strategies can be mocked independently
- **Improved Maintainability**: 63% reduction in main file size (220→81 lines)
- **Better Documentation**: Comprehensive TSDoc with examples throughout
- **Extensibility**: Easy to add new strategies or swap implementations

### Configuration System

Four settings in `package.json` contribute section:

- `minifyOnSave`: Auto-minify when saving files
- `minifyInNewFile`: Save to new file instead of overwriting
- `minifiedNewFilePrefix`: Customize suffix (`.min`, `-min`, `.compressed`, etc.)
- `autoOpenNewFile`: Automatically open newly created minified files in the editor

### File Validation Logic

Two-step validation before minification:

1. **File type**: Must be `css` or `javascript` language ID
2. **Content**: Must not be empty (shows appropriate error messages)

## Extension-Specific Patterns

### Dual Context Support

Commands work from both active editor AND file explorer:

```typescript
const editor = vscode.window.activeTextEditor;
const explorer = vscode.window.activeTextEditor?.document.uri;
// Handle both contexts with similar logic
```

### Minification Architecture

**CSS Minification (Local - v1.3.0+):**

- Uses `lightningcss` library v1.32.0 (Rust-based, ~60x faster)
- Offline minification without network dependency
- Full support for modern CSS: `@starting-style`, CSS Nesting, Color Level 5, etc.
- Features: whitespace/comment removal, rule merging, shorthand optimization, color optimization
- Strategy: `services/strategies/localCssMinifier.ts` → `minifyCss()`

**JavaScript Minification (Local - v1.3.0+):**

- Uses `oxc-minify` library (Rust-based, from the Oxc/Voidzero ecosystem)
- Offline minification without network dependency
- Features: variable mangling, dead code elimination, constant folding, statement joining
- Synchronous API via `minifySync()` for fast processing
- Strategy: `services/strategies/localJsMinifier.ts` → `minifyJs()`

### File Manipulation Approach

- **In-place**: Uses `WorkspaceEdit` to replace entire document content
- **New file**: Uses `vscode.workspace.fs.writeFile` with regex-based filename transformation
- **Auto-save**: Listens to `onDidSaveTextDocument` when `minifyOnSave` is enabled

### Key Files for Extension Development

### Core Files

- **`package.json`**: Command definitions, menus, keybindings, and configuration schema
- **`package.nls.json`**: Default English translations for all user-facing strings
- **`package.nls.es.json`**: Spanish translations with complete key coverage
- **`src/extension.ts`**: Clean entry point with command registration and lifecycle management
- **`webpack.config.cjs`**: Node.js target for VS Code extension bundling
- **`src/test/extension.test.ts`**: Comprehensive test suite with fixture-based testing
- **`.vscode/tasks.json`**: Optimized VS Code tasks for development and testing workflows
- **`.vscode/README.md`**: Complete guide for VS Code tasks usage and development workflows
