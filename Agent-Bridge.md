# Agent Bridge

> *"The best tool a developer never has to manually invoke."*

---

## The Problem

AI coding assistants are increasingly capable of understanding project structure, writing code, and suggesting changes. But they hit a hard wall at the Unreal Editor: they cannot create assets, rename files, set up directory structures, or perform any operation that requires the editor's runtime environment.

The gap is this: your AI assistant can generate the C++ code for a new Data Asset, but it cannot create the actual asset instance in the Content Browser, rename it, duplicate it, or organize it into the correct folder. That last-mile work — the repetitive, mechanical part — remains manual.

Multiply this by the dozens of Data Assets a typical PGX project requires (save configurations, audio channels, loading contexts, event handler registrations, registry definitions), and you have a significant amount of point-and-click work that an AI assistant should be able to handle but cannot.

---

## The Solution

The Agent Bridge runs an HTTP server inside the Unreal Editor. AI tools connect to it, authenticate with a token, and execute asset operations through a REST API — all within the editor's transactional system.

### REST API

11 endpoints organized into four groups:

**Asset Operations**
- Create new assets (Data Assets, Blueprints, directories)
- Duplicate existing assets with a new name and location
- Rename assets with all references updated
- Delete assets with dependency checking

**Chat Integration**
- Receive pending messages from the user (typed in the editor's chat panel)
- Send responses back to the editor for display
- Typing indicator for feedback during processing

**Plan Tracking**
- Create and update multi-step execution plans
- Track step-by-step progress
- Clear completed plans

**Session Management**
- Connect with session initialization
- Heartbeat for connection health monitoring

### Authentication

Every request must include an authentication token in the header. The token is configured in the editor's developer settings. Requests without a valid token are rejected. The server binds to localhost only — no remote access.

### Transactional Execution

Every mutation operation (create, rename, duplicate, delete) runs inside an editor transaction. This means:

- **Full undo/redo**: Ctrl+Z reverts any operation the AI performed
- **Atomic execution**: If an operation fails, no partial state remains
- **Audit trail**: Every transaction is recorded in the editor's history

The bridge also supports a dry-run mode: the AI can request validation of an operation plan without executing it. This allows the assistant to verify that paths are valid, assets exist, dependencies are met, and names are available — before making any changes.

### Automation Registry

The bridge maintains a catalog of available automation types. Each automation defines:

- A schema (what parameters it accepts)
- A version (for compatibility with evolving AI tools)
- Validation rules (what makes a request valid)
- Execution logic (what happens when it runs)

The catalog is queryable via the REST API, so an AI assistant can discover what operations are available, what parameters each one requires, and what constraints apply — without hardcoded knowledge.

---

## The Python Connector

A standalone Python script bridges the gap between CLI-based AI tools and the editor's HTTP server. The connector:

1. Polls the bridge for pending user messages (typed in the editor panel)
2. Invokes the AI CLI tool with the message as input
3. Streams the AI's response back to the editor panel
4. Maintains session persistence between interactions

The script uses only Python standard library — no pip dependencies. It handles connection retries, typing indicators, and session resumption. The AI tool runs in a subprocess with streaming JSON output, allowing real-time response display in the editor panel.

---

## The Inspector Panel

The Agent Bridge inspector panel shows:

- **Connection status**: Whether the HTTP server is running, the port, and authentication state
- **Automation catalog**: A browseable list of all registered automation types with their schemas
- **Execution history**: A chronological log of every operation the bridge has executed, with success/failure indicators and undo links
- **Chat interface**: A message panel for conversational interaction with the connected AI tool

---

## Architecture Decisions

### Why HTTP and not a plugin API?

AI tools run outside the editor process. They need a communication protocol that crosses process boundaries. HTTP is universal — every programming language has an HTTP client. Every AI tool can make REST calls. No custom SDKs, no IPC complexity, no platform-specific code.

### Why localhost only?

The bridge handles asset operations with write access to the project. Binding to localhost ensures that only processes on the same machine can reach it. Combined with token authentication, this provides reasonable security without the complexity of TLS certificates or network firewalls.

### Why transactions?

Unreal's transaction system is the correct undo/redo mechanism for editor operations. By wrapping every bridge operation in a transaction, the developer retains full control. If the AI makes a mistake, Ctrl+Z fixes it. This is not a safety theater — it is the standard Unreal Editor behavior applied to AI-initiated operations.

### Why a separate connector script?

Different AI tools have different invocation patterns. Some use REST APIs. Some use CLI tools. Some stream responses. Some batch them. By making the connector a separate script, the bridge does not need to know anything about the AI tool's interface. The connector adapts to the AI tool; the bridge adapts to the editor.

---

## Workflow Example

A typical workflow:

1. Developer opens the Agent Bridge panel in the editor
2. Types: "Create a new save configuration for the inventory system with 3 slots"
3. The connector picks up the message, invokes the AI tool
4. The AI tool calls the bridge's catalog endpoint to discover available automations
5. The AI tool builds a plan: create directory, create Data Asset, configure properties
6. The AI tool sends the plan to the bridge for validation (dry-run)
7. On validation success, the AI tool sends the execute command
8. The bridge creates the directory and asset inside a transaction
9. The editor panel shows the execution result
10. If the developer doesn't like the result: Ctrl+Z reverts everything

The developer never left the editor. The AI never needed to understand Unreal's internal APIs. The bridge translated between them.

---

## Limitations

- The bridge only handles asset-level operations (create, rename, duplicate, delete, organize). It does not modify C++ source code or Blueprint graphs.
- Operations run on the game thread — large batch operations may briefly block the editor.
- The chat interface is a convenience, not a replacement for the AI tool's full interface.
- The bridge does not persist state between editor sessions — plans and history are per-session.

---

## Resumen en Espanol

El Agent Bridge ejecuta un servidor HTTP dentro del editor Unreal con autenticacion por token. Expone 11 endpoints REST para operaciones de activos (crear, duplicar, renombrar, eliminar), chat conversacional, seguimiento de planes multi-paso y gestion de sesiones. Toda operacion de mutacion se ejecuta dentro de una transaccion del editor — soporte completo de deshacer/rehacer con Ctrl+Z. Un script conector en Python conecta herramientas CLI de IA con el servidor del bridge, usando solo la biblioteca estandar de Python sin dependencias externas. El catalogo de automatizaciones es consultable via API para que el asistente de IA descubra operaciones disponibles sin conocimiento hardcodeado. El panel inspector muestra estado de conexion, catalogo, historial de ejecucion e interfaz de chat. El bridge maneja operaciones a nivel de activos — no modifica codigo fuente C++ ni grafos Blueprint.
