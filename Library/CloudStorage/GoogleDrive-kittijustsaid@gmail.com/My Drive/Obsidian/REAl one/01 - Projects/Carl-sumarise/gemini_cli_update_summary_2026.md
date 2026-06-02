# Gemini CLI v0.40.0: The Agentic Orchestration Update (Detailed)

## 🚀 Architectural Overhaul
The Gemini CLI has transitioned from a simple tool-caller to a sophisticated **agentic orchestration engine**. This release (v0.40.0, April 28, 2026) centers on a decoupled **Frontend/Backend** architecture:
- **`packages/cli`**: Manages the REPL, history, and terminal rendering via Ink.
- **`packages/core`**: The orchestration core that handles model logic, prompt construction, and the unified **Tool Registry**.
- **ContextManager (v0.39.0+)**: A dedicated system that manages the flow of context and memory, significantly reducing token overhead while maintaining deep project awareness.

## 🧠 Hierarchical 4-Tier Memory System
A major pillar of v0.40.0 is the replacement of the legacy "black-box" memory with a transparent, Markdown-based hierarchy. This allows for fine-grained control over how the agent "remembers" instructions:

1.  **Subdirectory (Tier 1)**: Scoped to specific folders (`./src/GEMINI.md`). Overrides all higher tiers for local context.
2.  **Project (Tier 2)**: Team-shared conventions in the root `./GEMINI.md`. Committed to Git.
3.  **Private Project (Tier 3)**: User-specific local notes (e.g., machine setup) in `~/.gemini/tmp/MEMORY.md`.
4.  **Global Personal (Tier 4)**: Cross-project user identity and coding style in `~/.gemini/GEMINI.md`.

*Logic:* Precedence follows a **Specific-to-General** flow, where Tier 1 overrides Tier 4.

## 🔌 Model Context Protocol (MCP) Mastery
v0.40.0 finalizes the integration of MCP, enabling the agent to interact with a vast ecosystem of external data:
- **`list_mcp_resources`**: Discovers URIs and descriptions of data [[Sources|sources]] exposed by connected MCP servers.
- **`read_mcp_resource`**: Directly retrieves content from external [[Brain-Rot-Research|sources]] (e.g., live database schemas, documentation, or real-time metrics).
- **Orchestration**: The CLI automatically polls connected servers during discovery to build a real-time capability map.

## 🛠️ Performance & UX Innovations
- **Offline Search**: Bundled `ripgrep` binaries within the SEA enable high-speed codebase searching without an internet connection.
- **Local Gemma Support**: Initial experimental support for local Gemma models used for **intelligent model routing** and reasoning.
- **Task Tracker**: A new internal graph-based system to monitor and validate complex, multi-step engineering tasks.
- **Compact Narrative Flow**: Introduced "Topics" and structured tool outputs to keep session history readable and focused.
- **Accessibility & UX**: Added `/memory inbox` to review session-derived skills and GitHub-style colorblind-friendly themes.

## 🛡️ Security Hardening
- **Workspace Trust**: Mandatory confirmation for folder trust in headless and IDE environments.
- **Command Validation**: Stricter allowlisting for core tools to prevent accidental RCE, especially in automated `--yolo` modes.
- **Sandbox Utilities**: Integration with macOS Seatbelt and Docker-specific path restrictions for isolated execution.

---
*Deep Dive by Carl — Research Specialist*
