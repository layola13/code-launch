# code-launch

Launcher for [Codex CLI](https://chatgpt.com/codex) that routes its **Responses API** traffic through a local translation proxy to a **standard OpenAI Chat Completions** endpoint.

**No secrets or private endpoints are hard-coded.** Configure everything via `.env` or environment variables.

---

## Architecture & Implementation Principles (实现原理)

`code-launch` functions as a lightweight middleware layer bridging Codex's proprietary Responses API protocol with standard OpenAI Chat Completions endpoints:

```
+-----------+                   +--------------------+                   +---------------+
|           |  Responses API    |                    |  Chat Completions |               |
| Codex CLI | ----------------> | code-launch Proxy  | ----------------> | Upstream LLM  |
|           |  (Local Port)     | (Python Web Server)|  (Authorization)  | (OpenAI / AI) |
|           | <---------------- |                    | <---------------- |               |
+-----------+    SSE Stream     +--------------------+    SSE Stream     +---------------+
```

### 1. Dynamic Port allocation & Proxy Threading
* When you run `code-launch`, it locates a dynamic free TCP port on `127.0.0.1`.
* It spawns a background `ThreadingHTTPServer` (using HTTP/1.1 protocols) in a daemon thread.
* The main thread then runs the `codex` CLI as a subprocess, injecting custom configuration flags to redirect the default model provider endpoints to the proxy:
  - `-c model_provider="code_launch"`
  - `-c model_providers.code_launch={name="code-launch proxy",base_url="http://127.0.0.1:{port}/v1",wire_api="responses"}`

### 2. Request Translation (`Responses` -> `Chat Completions`)
The proxy intercepts the `POST /v1/responses` request payload and constructs a standard OpenAI `/v1/chat/completions` payload:
* **System Instructions**: Prepends top-level `instructions` as a `system` message.
* **Message Thread Mapping**: Translates user messages (`type: message`) and assistant messages (`type: assistant_message`) into corresponding OpenAI messages list.
* **Tool-Use Mapping**: Decodes assistant tool-use requests (`type: function_call`, `custom_tool_call`) and tool execution results (`type: function_call_output`, etc.) to standard `tool` roles with matching `tool_call_id`.
* **Namespaced Tool Declarations**: Flattens nested/namespaced tool definitions (e.g. `fs.read_file`) into flattened OpenAI function declarations (e.g. `fs__read_file`) to satisfy standard OpenAPI schemas.

### 3. SSE Stream Translation (`Chat Completions` -> `Responses`)
For streaming request execution (`stream: true`), the proxy converts the incoming OpenAI Server-Sent Events (SSE) stream back into ChatGPT-compatible Responses SSE events:
* **Initial Connection**: Emits `response.created`.
* **Content Delta Output**: Streams incremental text pieces via `response.output_text.delta`.
* **Assistant Message Packaging**: Groups streamed text blocks within `response.output_item.added` and finalizes with `response.output_text.done` and `response.output_item.done`.
* **Terminal Markers**: Concludes the event stream with `response.done` and `response.completed`.

### 4. HTTP/1.1 Chunked Transfer-Encoding
* The translation proxy enforces `protocol_version = "HTTP/1.1"` in its HTTP handler. This ensures that the web socket server responds using HTTP/1.1 and correctly drives chunked transfer encoding (`Transfer-Encoding: chunked`) required by Codex CLI's HTTP engine (reqwest/hyper) to process real-time streams without socket connection teardown.

### 5. Token Usage Tracking
* It monitors and parses the final SSE chunk from the upstream API to extract `usage` data (`prompt_tokens`, `completion_tokens`).
* It inserts these numbers back into the final `response.done` and `response.completed` payloads, allowing Codex's TUI/CLI interface to report precise token statistics.

---

## Quick start

### 1. Install (wrapper in ~/.local/bin + config template)

```bash
./install.sh
```
`./install.sh` also auto-installs the upstream CLI when it is missing (use `--skip-cli` to opt out).

### 2. Edit user config

```bash
$EDITOR ~/.config/code-launch/.env
```

### 3. Ensure PATH and run

```bash
export PATH="$HOME/.local/bin:$PATH"
code-launch
code-launch exec "hello"
```

## Configuration

### Required

| Variable | Meaning |
|----------|---------|
| `CODE_LAUNCH_BASE_URL` | OpenAI-compatible base, e.g. `https://api.openai.com/v1` |
| `CODE_LAUNCH_MODEL` | Real model name sent to `/chat/completions`, e.g. `gpt-4o` |
| `CODE_LAUNCH_API_KEY` | Bearer token |

### Optional

| Variable | Meaning |
|----------|---------|
| `CODE_LAUNCH_WIRE_API` | Upstream protocol mode: `"responses"` (direct forward, default) or `"chat"` (translate Responses to standard Chat Completions) |
| `CODE_LAUNCH_REASONING_EFFORT` | Default reasoning effort fallback (`"low"`, `"medium"`, `"high"` - only for reasoning models) |
| `CODE_LAUNCH_MAX_COMPLETION_TOKENS` | Default maximum completion tokens (thinking limit fallback) |
| `CODE_LAUNCH_MAX_TOKENS` | Default maximum context tokens limit fallback |
| `CODE_LAUNCH_CLI_MODEL` | Default display model (default `gpt-4o`) |
| `CODE_BIN` | Path to `codex` binary (default `codex`) |
| `CODE_LAUNCH_PORT` | Fixed proxy port |
| `CODE_LAUNCH_VERBOSE` | Enable proxy logging (`1` or `true`) |

### `.env` load priority

1. `CODE_LAUNCH_ENV` if set
2. Package directory `.env` (launcher-local, next to `main.py`)
3. `./.env` or `./.code-launch.env` (cwd)
4. Parent directories (up to 6 levels)
5. `~/.config/code-launch/.env`
6. `~/.code-launch.env`

For code-launch-managed keys (`CODE_LAUNCH_*` and `CODE_BIN`), higher-priority `.env` files override stale shell exports.

## Usage (same flags as codex)

```bash
code-launch
code-launch exec "reply with hello"
CODE_LAUNCH_VERBOSE=true code-launch exec "hello"
```
