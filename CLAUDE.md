# CLAUDE.md - OpenCode Codebase Guide for AI Assistants

This document provides a comprehensive guide to the OpenCode codebase structure, development workflows, and conventions specifically designed for AI assistants working on this project.

## Project Overview

**OpenCode** is an AI-powered coding agent built for the terminal. It's a 100% open-source alternative to Claude Code with several key features:

- Provider-agnostic (supports Claude, OpenAI, Google, Bedrock, and local models)
- Built-in LSP (Language Server Protocol) support for code intelligence
- Terminal UI (TUI) built with SolidJS and OpenTUI
- Client/server architecture supporting multiple client types (TUI, web console, desktop, VSCode)
- MCP (Model Context Protocol) and ACP (Agent Client Protocol) integration
- Plugin system for extensibility

**Repository:** https://github.com/sst/opencode
**Package Manager:** Bun 1.3+
**Main Language:** TypeScript 5.8.2

## Repository Structure

This is a **Bun workspace monorepo** with the following top-level structure:

```
/home/user/codeagent/
├── packages/          # Main monorepo packages (15 packages)
│   ├── opencode/      # 🎯 Core CLI application and server
│   ├── sdk/           # Multi-language SDKs (JS, Go, Python)
│   ├── plugin/        # Plugin system API
│   ├── ui/            # Shared SolidJS UI components
│   ├── console/       # Web console (multi-package)
│   ├── web/           # Marketing/docs website (Astro)
│   ├── desktop/       # Desktop application
│   ├── extensions/    # IDE extensions (Zed)
│   ├── script/        # Build scripts
│   ├── util/          # Shared utilities
│   ├── function/      # Serverless functions
│   ├── slack/         # Slack integration
│   └── identity/      # Brand assets
├── sdks/              # Additional SDKs
│   └── vscode/        # VSCode extension
├── infra/             # SST infrastructure as code
├── .opencode/         # Configuration examples
│   ├── agent/         # Custom agent definitions (.md)
│   ├── command/       # Custom slash commands (.md)
│   └── themes/        # Custom themes
├── .github/           # CI/CD workflows
├── script/            # Root-level build scripts
├── specs/             # Project specifications
├── nix/               # Nix packaging
└── patches/           # NPM package patches
```

### Critical Packages

#### `packages/opencode` - Core Application

The heart of OpenCode. Directory structure:

```
packages/opencode/src/
├── acp/              # Agent Client Protocol
├── agent/            # Agent system (build, plan, general)
├── auth/             # Authentication
├── bus/              # Event bus
├── cli/              # CLI commands and TUI
│   ├── cmd/          # Command implementations
│   └── cmd/tui/      # SolidJS Terminal UI components
├── command/          # Slash command system
├── config/           # Configuration parsing
├── file/             # File operations, ignore patterns
├── format/           # Code formatters
├── global/           # Global state
├── ide/              # IDE integrations
├── installation/     # Installation utilities
├── lsp/              # Language Server Protocol
├── mcp/              # Model Context Protocol
├── patch/            # Patch application system
├── permission/       # Permission system (for plan agent)
├── plugin/           # Plugin loading
├── project/          # Project and instance management
├── provider/         # AI provider abstraction
├── server/           # Hono HTTP server
├── session/          # Session management, messages, prompts
├── share/            # Share functionality
├── snapshot/         # Session snapshots
├── storage/          # Persistent storage
├── tool/             # Tool implementations (🔧 see below)
└── util/             # Utilities
```

**Key Tool Files** (`packages/opencode/src/tool/`):
- `bash.ts` - Execute shell commands
- `read.ts` - Read file contents
- `write.ts` - Write new files
- `edit.ts` - Edit existing files
- `multiedit.ts` - Edit multiple files
- `glob.ts` - File pattern matching
- `grep.ts` - Content search
- `patch.ts` - Apply patches
- `lsp-hover.ts` - LSP hover information
- `lsp-diagnostics.ts` - LSP diagnostics
- `websearch.ts` - Web search
- `webfetch.ts` - Fetch web content
- `task.ts` - Delegate to subagents
- `todo.ts` - Todo list management
- `registry.ts` - Tool registration system

#### `packages/sdk` - Multi-Language SDKs

- `/js` - TypeScript/JavaScript SDK (generated from OpenAPI spec)
- `/go` - Go SDK (comprehensive, with tests)
- `/python` - Python SDK (uses `uv` for package management)
- `/stainless` - Stainless API specification

**Important:** After modifying `packages/opencode/src/server/server.ts`, run `./packages/sdk/js/script/build.ts` to regenerate the JS SDK.

#### `packages/console` - Web Console

Multi-package console application:
- `/app` - SolidJS/SolidStart frontend
- `/core` - Backend logic with Drizzle ORM
- `/function` - Cloudflare Workers functions
- `/mail` - Email templates (JSX Email)
- `/resource` - Shared resources

#### `packages/web` - Website

Marketing and documentation site built with Astro and Starlight.

## Tech Stack

### Runtime & Build Tools
- **Runtime:** Bun 1.3+ (package manager, runtime, bundler)
- **Build Tool:** Turbo (monorepo task runner)
- **Language:** TypeScript 5.8.2

### Frontend
- **UI Framework:** SolidJS 1.9.9
- **TUI Framework:** OpenTUI (`@opentui/core`, `@opentui/solid`)
- **Styling:** Tailwind CSS 4.1.11
- **Components:** Kobalte (accessible components)
- **Syntax Highlighting:** Shiki

### Backend
- **Web Framework:** Hono 4.7.10 (lightweight, edge-compatible)
- **Schema Validation:** Zod 4.1.8
- **Database ORM:** Drizzle ORM (for console)
- **Database:** PlanetScale (MySQL)

### AI/LLM
- **AI SDK:** Vercel AI SDK 5.0.97
- **Providers:** Claude, OpenAI, Google Vertex, Amazon Bedrock
- **MCP:** Model Context Protocol (`@modelcontextprotocol/sdk`)
- **ACP:** Agent Client Protocol (`@agentclientprotocol/sdk`)

### Code Intelligence
- **LSP:** Language Server Protocol (`vscode-jsonrpc`)
- **Tree-sitter:** `web-tree-sitter`, `tree-sitter-bash`
- **File Watching:** `@parcel/watcher`, `chokidar`
- **Diff/Patch:** `@pierre/precision-diffs`, `diff`

### Infrastructure
- **IaC:** SST 3.17.23 (Serverless Stack)
- **Deployment:** Cloudflare Workers/Pages
- **Auth:** OpenAuth (`@openauthjs/openauth`)

### Testing
- **Test Runner:** Bun's built-in test runner
- **Test Location:** `/packages/opencode/test/`

## Development Workflow

### Initial Setup

```bash
# Clone and install
git clone https://github.com/sst/opencode
cd opencode
bun install
```

### Common Commands

```bash
# Development
bun dev                  # Run dev server (packages/opencode)
bun dev spawn            # Run dev server for debugging (server in separate process)

# Type Checking
bun turbo typecheck      # Type check all packages

# Testing
bun test                 # Run tests in current package
bun turbo test           # Run tests across monorepo
bun run --cwd packages/opencode test  # Run opencode tests specifically

# Building
bun run --cwd packages/opencode script/build.ts  # Build OpenCode binaries
```

### Build Process

The main build script is at `packages/opencode/script/build.ts`. It:
- Compiles Bun binaries for multiple platforms:
  - Linux (arm64, x64, with glibc/musl variants, AVX2/baseline)
  - macOS (arm64, x64)
  - Windows (x64)
- Uses Bun.build with SolidJS plugin for TUI
- Generates platform-specific binaries in `/dist`

### Debugging

**Recommended Approach:**
```bash
# Run with inspector and attach debugger
bun run --inspect=ws://localhost:6499/ dev

# Or set environment variable
export BUN_OPTIONS=--inspect=ws://localhost:6499/
bun dev
```

**Important Caveats:**
- `*.tsx` files won't have breakpoints correctly mapped due to BunPlugin limitations
- Use `debugger;` statements in `.tsx` files for debugging
- For TUI breakpoints in server code, use `bun dev spawn` instead of `bun dev`
- Launch configurations with `"request": "launch"` may have issues
- VSCode JavaScript Debug Terminal may not map breakpoints correctly

**VSCode Setup:**
See `.vscode/settings.example.json` and `.vscode/launch.example.json` for example configurations.

## Code Conventions

### Style Guidelines

These conventions are from `AGENTS.md` and `CONTRIBUTING.md`:

**DO:**
- ✅ Keep logic in single functions unless composable/reusable
- ✅ Use Bun APIs when possible (e.g., `Bun.file()`, `Bun.sleep()`)
- ✅ Prefer `.catch(...)` over `try/catch` when possible
- ✅ Use precise types instead of `any`
- ✅ Prefer `const` over `let` (immutable patterns)
- ✅ Choose concise single-word variable names when descriptive
- ✅ Use parallel tool calls when applicable

**DON'T:**
- ❌ Unnecessary destructuring of variables
- ❌ `else` statements (unless absolutely necessary)
- ❌ Excessive use of `try/catch` blocks
- ❌ Using `any` type
- ❌ Using `let` statements (prefer immutability)
- ❌ Verbose function decomposition without clear reuse benefits

### Code Style Example

```typescript
// ✅ Good
const result = await fetchData()
  .catch(err => {
    console.error(err)
    return null
  })

if (!result) return
// ... handle result

// ❌ Avoid
try {
  const result = await fetchData()
  if (result) {
    // ... handle result
  } else {
    // ... handle error
  }
} catch (err) {
  console.error(err)
}
```

### TypeScript Configuration

Base config extends `@tsconfig/bun`:
```jsonc
{
  "extends": "@tsconfig/bun",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### Editor Configuration

From `.editorconfig`:
- Indent: 2 spaces
- Charset: UTF-8
- Line endings: LF
- Trim trailing whitespace: Yes
- Insert final newline: Yes

## Architecture Patterns

### Agent System

OpenCode includes multiple built-in agents:

1. **build** - Default agent with full access for development work
2. **plan** - Read-only agent for analysis and code exploration
   - Denies file edits by default
   - Asks permission before running bash commands
   - Ideal for exploring unfamiliar codebases
3. **general** - Subagent for complex searches and multi-step tasks

**Agent Definitions:**
- Located in `.opencode/agent/*.md`
- Markdown-based configuration
- Can create custom agents with specific prompts and constraints

**Switching Agents:**
- Use `Tab` key in TUI to switch between build and plan
- Use `@general` in messages to invoke general subagent

### Tool System

Tools are the primary way agents interact with the codebase:

- **Registry Pattern:** Tools are registered in `tool/registry.ts`
- **Modular Design:** Each tool is a separate file in `tool/`
- **Type Safety:** Tools use Zod schemas for validation
- **Extensibility:** Plugins can add custom tools

**Common Tools:**
- File Operations: `read`, `write`, `edit`, `multiedit`, `glob`, `grep`
- Shell: `bash`, `ls`
- LSP: `lsp-hover`, `lsp-diagnostics`
- Web: `websearch`, `webfetch`
- Delegation: `task` (invoke subagents)
- Patch: `patch` (apply unified diffs)
- Todo: `todo` (task tracking)

### Session Management

Sessions track conversations and maintain state:

- **Project-based:** Sessions belong to projects
- **Snapshots:** Support for session snapshots and revert
- **Compaction:** Can compact long sessions to reduce context
- **Messages:** Structured message format with parts
- **Permissions:** Permission requests for potentially dangerous operations
- **Todos:** Built-in todo tracking within sessions

**API Structure:**
```
POST /project/:projectID/session              # Create session
GET  /project/:projectID/session/:sessionID    # Get session
POST /project/:projectID/session/:sessionID/message  # Send message
POST /project/:projectID/session/:sessionID/compact  # Compact session
POST /project/:projectID/session/:sessionID/revert   # Revert session
```

See `specs/project.md` for full API documentation.

### Provider Abstraction

OpenCode supports multiple AI providers through a unified interface:

- **Provider Types:** Claude (Anthropic), OpenAI, Google Vertex, Amazon Bedrock, OpenCode Zen
- **Configuration:** `.opencode/opencode.jsonc` - provider settings
- **Authentication:** Provider-specific auth handling
- **Model Transformation:** Normalize different provider formats
- **Custom Providers:** Can add custom providers via configuration

### Plugin System

Extend OpenCode functionality with plugins:

- **Plugin API:** `@opencode-ai/plugin` package
- **Configuration:** `.opencode/opencode.jsonc` - `plugin` array
- **Example Plugin:** `opencode-openai-codex-auth`
- **Tool Plugins:** Plugins can register custom tools

### Client/Server Architecture

OpenCode runs as a server with multiple client types:

- **Server:** Hono-based HTTP server (`packages/opencode/src/server/`)
- **Clients:**
  - TUI (Terminal UI) - primary interface
  - Desktop app - Electron-like desktop application
  - Web console - Browser-based interface
  - VSCode extension - IDE integration
  - ACP clients - Custom clients via Agent Client Protocol

**Communication:** HTTP/REST API with SSE for streaming

## Configuration Files

### Root Configuration

**`package.json`** - Workspace configuration
- Bun workspace definitions
- Workspace catalog for shared dependencies
- Scripts: `dev`, `typecheck`, `prepare`
- Prettier config (no semicolons, 120 print width)

**`turbo.json`** - Monorepo build configuration
- Tasks: `typecheck`, `build`, `opencode#test`
- Build dependencies and outputs

**`bunfig.toml`** - Bun configuration
```toml
[install]
exact = true
```

**`sst.config.ts`** - Infrastructure configuration
- Cloudflare deployment settings
- Stage configuration

**`flake.nix`** - Nix package definition
- Multi-platform support
- Hash updates tracked in `nix/hashes.json`

### OpenCode Configuration

**`.opencode/opencode.jsonc`** - Project-specific OpenCode config
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["opencode-openai-codex-auth"],
  "provider": {
    "opencode": {
      "options": {
        // "baseURL": "http://localhost:8080"
      }
    }
  }
}
```

**Schema:** https://opencode.ai/config.json

**Custom Agents:** `.opencode/agent/*.md`
- Markdown files defining custom agents
- Example: `git-committer.md`, `docs.md`

**Custom Commands:** `.opencode/command/*.md`
- Markdown files defining slash commands
- Can be invoked with `/command-name`

**Custom Themes:** `.opencode/themes/`
- JSON/JSONC theme definitions

## Testing

### Test Organization

Tests are located in `packages/opencode/test/`:

```
test/
├── agent.test.ts           # Agent configuration
├── config.test.ts          # Configuration parsing
├── file.test.ts            # File ignore patterns
├── ide.test.ts             # IDE integration
├── lsp.test.ts             # LSP client
├── patch.test.ts           # Patch application
├── project.test.ts         # Project management
├── provider.test.ts        # Provider transformations
├── session.test.ts         # Session lifecycle
├── snapshot.test.ts        # Snapshots
├── tool/
│   ├── bash.test.ts        # Bash tool
│   └── patch.test.ts       # Patch tool
└── util/                   # Utility tests
```

### Running Tests

```bash
# Run all tests in packages/opencode
cd packages/opencode
bun test

# Run specific test file
bun test test/session.test.ts

# Run tests across monorepo
bun turbo test
```

### Writing Tests

Use Bun's built-in test framework:

```typescript
import { describe, it, expect } from "bun:test"

describe("MyFeature", () => {
  it("should do something", () => {
    const result = myFunction()
    expect(result).toBe(expected)
  })
})
```

## CI/CD

### GitHub Actions Workflows

Located in `.github/workflows/`:

**Main Workflows:**
- `publish.yml` - Release workflow (NPM, GitHub, Homebrew, Scoop, AUR, Docker)
- `test.yml` - CI testing
- `typecheck.yml` - Type checking
- `deploy.yml` - Deployment
- `format.yml` - Code formatting
- `stats.yml` - Download statistics
- `publish-vscode.yml` - VSCode extension publishing
- `publish-github-action.yml` - GitHub Action publishing
- `sync-zed-extension.yml` - Zed extension syncing
- `update-nix-hashes.yml` - Nix hash updates

**Pre-push Hook (Husky):**
- Configured in `.husky/`
- Runs code quality checks before push

## Common Tasks for AI Assistants

### Adding a New Tool

1. Create tool file in `packages/opencode/src/tool/my-tool.ts`
2. Define Zod schema for parameters
3. Implement tool logic
4. Register in `packages/opencode/src/tool/registry.ts`
5. Add tests in `packages/opencode/test/tool/my-tool.test.ts`

### Adding LSP Support for a Language

1. Add language server configuration in `packages/opencode/src/lsp/`
2. Update LSP client to handle language-specific features
3. Add formatter if needed in `packages/opencode/src/format/`
4. Test with representative codebase

### Adding a New Provider

1. Add provider implementation in `packages/opencode/src/provider/`
2. Implement provider interface (authentication, model transformation)
3. Add provider to configuration schema
4. Update documentation
5. Test with provider's API

### Modifying the TUI

1. TUI components are in `packages/opencode/src/cli/cmd/tui/`
2. Written in SolidJS with OpenTUI
3. Uses reactive patterns (signals, stores, contexts)
4. Shared UI components in `packages/ui/`
5. Note: Breakpoints in `.tsx` files won't work correctly (use `debugger;`)

### Working with Sessions

1. Session logic in `packages/opencode/src/session/`
2. Message handling in `session/message.ts`
3. Prompts in `session/prompt.ts`
4. Session state management in `session/session.ts`
5. API routes in `packages/opencode/src/server/server.ts`

### Updating the API

1. Modify routes in `packages/opencode/src/server/server.ts`
2. Update OpenAPI specification if using hono-openapi
3. **Important:** Regenerate JS SDK: `./packages/sdk/js/script/build.ts`
4. Update other SDKs (Go, Python) if needed
5. Update API documentation in `specs/project.md`

## Pull Request Guidelines

### Before Submitting

- ✅ Keep PRs small and focused
- ✅ Link relevant issue(s)
- ✅ Explain the issue and why your change fixes it
- ✅ Check if similar functionality exists elsewhere
- ✅ Run type checking: `bun turbo typecheck`
- ✅ Run tests: `bun turbo test`
- ❌ Avoid verbose LLM-generated PR descriptions

### Types of Contributions Welcome

- Bug fixes
- Additional LSPs / Formatters
- Improvements to LLM performance
- Support for new providers
- Fixes for environment-specific quirks
- Missing standard behavior
- Documentation improvements

### Requires Design Review

UI or core product features must go through design review with the core team before implementation. Open an issue first to discuss.

### Good First Issues

Look for issues labeled:
- `help wanted`
- `good first issue`
- `bug`
- `perf`

## Important File Paths Reference

### Core Application Files
- `packages/opencode/src/index.ts` - Main entry point
- `packages/opencode/src/server/server.ts` - HTTP server routes
- `packages/opencode/src/cli/cmd/tui/index.tsx` - TUI entry point

### Configuration
- `.opencode/opencode.jsonc` - OpenCode project config
- `package.json` - Workspace config
- `turbo.json` - Build config
- `tsconfig.json` - TypeScript config
- `bunfig.toml` - Bun config

### Documentation
- `README.md` - Main documentation
- `CONTRIBUTING.md` - Contribution guidelines
- `AGENTS.md` - Agent coding conventions
- `specs/project.md` - API specifications

### Build/Infrastructure
- `packages/opencode/script/build.ts` - Build script
- `sst.config.ts` - Infrastructure as code
- `infra/` - Infrastructure definitions

## Additional Resources

- **Website:** https://opencode.ai
- **Documentation:** https://opencode.ai/docs
- **Discord:** https://discord.gg/opencode
- **GitHub:** https://github.com/sst/opencode
- **NPM:** https://www.npmjs.com/package/opencode-ai

## Quick Reference for AI Assistants

### Key Principles
1. **Read First:** Always read files before modifying them
2. **Parallel Tools:** Use parallel tool calls when operations are independent
3. **Bun APIs:** Prefer Bun APIs over Node.js equivalents
4. **Immutability:** Avoid `let`, prefer `const` and immutable patterns
5. **Type Safety:** Avoid `any`, use precise types
6. **Test Coverage:** Add tests for new functionality

### Command Shortcuts
```bash
bun dev              # Start dev server
bun turbo typecheck  # Type check all
bun test             # Run tests
```

### When Working on OpenCode
- Read `AGENTS.md` for coding style
- Check `CONTRIBUTING.md` for PR guidelines
- Review `specs/project.md` for API structure
- Follow patterns in existing code
- Add tests for new features
- Update SDK after API changes

### Architecture at a Glance
```
User → TUI/Desktop/Web/VSCode → HTTP Server → Session → Agent → Tools → Codebase
                                                  ↓
                                              Provider → LLM
                                                  ↓
                                              LSP/MCP/ACP
```

---

**Last Updated:** 2025-11-21
**OpenCode Version:** 1.0.85
**For AI Assistants:** This document should be updated when major architectural changes occur or new patterns are established.
