---
name: kyronix
description: Best-practice guide for building, configuring, and deploying AI agents with Kyronix (Kyronix Core, @kyronixai/cli, @kyronixai/runtime, @kyronixai/executer, runtime-go, executor-go, agent.yml, and KML tools). Use whenever an AI coding agent is writing Kyronix code, scaffolding an agent, configuring agent.yml, or wiring Runtime and Executor SDKs.
---

# Kyronix Best Practices Skill

Use this skill when building AI agents on **Kyronix** (`https://kyronix.tech` · API `https://api.kyronix.tech`).

---

## 1. Core Architecture (Never Mix Layers)

Kyronix strictly separates **cloud reasoning** from **local tool execution**:

| Layer | Where it runs | Package | Responsibility |
| --- | --- | --- | --- |
| **Kyronix Core** | Cloud (`api.kyronix.tech`) | Managed | Prompt compilation, BYOK LLM routing (0% markup), Valkey hot cache, Postgres/MongoDB logs, billing |
| **Runtime SDK** | Your backend / server | `@kyronixai/runtime` (TS) / `github.com/kyronixai/runtime-go` (Go) | Session lifecycle (`initChat`, `loadChat`, `stream`, `closeChat`), WebSocket tunnel server/client |
| **Executor SDK** | User's machine / client | `@kyronixai/executer` (TS) / `github.com/kyronixai/executor-go` (Go) | Parses KML `<tool>` tags, runs 22 built-in + custom handlers locally, handles permission prompts |

**Golden Rules:**
1. **Never put `KYRONIX_API_KEY` (`kyr_...`) in client/browser code.** Keep it on your Runtime server (`server/`).
2. **Never execute local filesystem/terminal tools on the cloud server if they belong on the user's machine.** Bridge Runtime ↔ Executor over `WS /api/ws` or your app's WebSocket tunnel.
3. **Always close sessions** (`closeChat(sessionId)`) when a conversation ends so Valkey state flushes to PostgreSQL and credits settle cleanly.

---

## 2. `agent.yml` Best Practices (`tools.inbuilt` vs `tools.custom`)

When defining an agent in `agent.yml`:
- **Declare built-in tools by name only** under `tools.inbuilt`. Do **not** manually rewrite descriptions or parameter schemas for built-in tools — `kyronix deploy` resolves their official schemas from Kyronix Core automatically.
- **Define only your custom tools** under `tools.custom`.

```yaml
name: repo-fixer
description: Reads workspace files, runs tests, and raises GitHub PRs.
tools:
  inbuilt:
    - read_file
    - write_file
    - list_dir
    - terminal
    - git_branch
    - git_commit
  custom:
    - name: raise_pull_request
      description: Open a GitHub pull request from the current branch.
      parameters:
        title:
          type: string
          description: Pull request title
          required: true
        body:
          type: string
          description: Pull request description
```

For `inbuilt` entries, you can use a plain string (`- read_file`) or an object (`{ name: read_file, sourceAgent?: "...", disabled?: false }`).

---

## 3. CLI Workflow (`@kyronixai/cli`)

```bash
npm install -g @kyronixai/cli
kyronix login
kyronix init my-agent        # Scaffolds client/ (Executor + UI) + server/ (Runtime + WS tunnel) + agent.yml
cd my-agent
kyronix deploy               # Syncs agent.yml & resolves tools.inbuilt
kyronix logs                 # Inspects session traces & tool calls
```

---

## 4. Runtime SDK Patterns

### TypeScript (`@kyronixai/runtime`)
```ts
import { Kyronix } from "@kyronixai/runtime";

const kyronix = new Kyronix({ apiKey: process.env.KYRONIX_API_KEY! });

// 1. Provision or warm a session
const session = await kyronix.initChat({
  customAgentId: process.env.KYRONIX_AGENT_ID,
});
// To resume an existing session from Postgres into Valkey:
// const session = await kyronix.loadChat(existingSessionId);

// 2. Stream response & KML tool calls
const res = await kyronix.streamCustomAgent({
  sessionId: session.getId(),
  customAgentId: process.env.KYRONIX_AGENT_ID!,
  input: "Fix the failing auth test and open a PR",
  onToken: (token) => process.stdout.write(token),
});

// 3. Dispatch KML over WebSocket if connected
// await kyronix.executeKmlOverWs(res.output);

// 4. Always flush & settle when done
await kyronix.closeChat(session.getId());
```

### Go (`github.com/kyronixai/runtime-go`)
```go
client, err := runtime.NewClient(runtime.Config{
    APIKey: os.Getenv("KYRONIX_API_KEY"),
})
if err != nil {
    log.Fatal(err)
}

sess, err := client.InitChat(ctx)
if err != nil {
    log.Fatal(err)
}
defer sess.Close(ctx)

resp, err := sess.Stream(ctx, runtime.StreamOptions{
    CustomAgentID: os.Getenv("KYRONIX_AGENT_ID"),
    Input:         "Summarize recent traces",
    OnChunk: func(token string) error {
        fmt.Print(token)
        return nil
    },
})
```

---

## 5. WebSocket Tunnel & Multi-Turn Tool Loop (Coding Studio Pattern)

For desktop apps, CLIs, and web IDEs (like **Kyronix Coding Studio**), the **Runtime server** accepts a WebSocket from the **client Executor**, streams tokens to the UI over SSE, and dispatches any `<tool>` KML blocks to the client over the WebSocket tunnel in a multi-turn loop.

### Go Server (`runtime-go`) + Go Client (`executor-go`)
```go
// Server: accept WebSocket tunnel from client executor
mux.HandleFunc("/api/ws", func(w http.ResponseWriter, r *http.Request) {
    conn, err := runtime.AcceptWebSocket(w, r)
    if err != nil {
        return
    }
    rtClient.SetWebSocket(conn)
})

// Server: multi-turn agent loop
nextInput := userPrompt
for turn := 0; turn < 5; turn++ {
    replyText := streamTurnOverSSE(ctx, sess, nextInput)
    if !strings.Contains(replyText, "<tool") {
        break
    }

    // Dispatch KML to the client machine over WebSocket and wait for results
    results, err := rtClient.ExecuteKmlOverWs(ctx, replyText)
    if err != nil || len(results) == 0 {
        break
    }

    var sb strings.Builder
    sb.WriteString("Local tool execution results:\n")
    for _, res := range results {
        sb.WriteString(fmt.Sprintf("<tool_result name=%q success=%t>\n%s\n%s</tool_result>\n",
            res.Tool, res.Success, res.Output, res.Error))
    }
    nextInput = sb.String()
}
```

```go
// Client (Coding Studio desktop / local worker): connect executor to server WS
exec, err := executor.NewKyronixExecutorWithOptions(ctx, executor.Options{
    BasePath:            workspaceDir,
    WSURL:               wsURL, // e.g. wss://your-server/api/ws or ws://localhost:3001/ws
    Headers:             http.Header{"Authorization": {"Bearer " + token}},
    OnPermissionRequest: permissionHandler,
    OnCommandOutput:     commandOutputHandler,
    OnKMLResults: func(results []executor.ExecutionResult, filesEdited []executor.FileEditStat) {
        emitToolResultsToUI(results, filesEdited)
    },
    OnWSError: func(err error) {
        log.Printf("WS error: %v", err)
    },
})
defer exec.Close()
```

### TypeScript Server (`@kyronixai/runtime`) + Client (`@kyronixai/executer`)
```ts
// Server: attach WebSocket & run multi-turn KML loop
wss.on("connection", (ws) => {
  (runtimeClient as any).config.ws = ws;
});

// Inside chat handler loop:
if (fullReply.includes("<tool")) {
  const results = await runtimeClient.executeKmlOverWs(fullReply);
  nextInput =
    "Local tool execution results:\n" +
    results
      .map(
        (r: any) =>
          `<tool_result name="${r.tool}" success="${Boolean(r.success)}">\n${r.output || ""}\n${r.error || ""}</tool_result>`,
      )
      .join("\n");
}

// Client: connect KyronixExecuter to server WS tunnel
import { KyronixExecuter } from "@kyronixai/executer";
const client = new KyronixExecuter({ wsUrl: "ws://localhost:3001/ws" });
```

---

## 6. Executor SDK Patterns (Permission Gating + Custom Tools)

Always register `onPermissionRequest` before executing untrusted `terminal` or destructive tools in user-facing apps.

### TypeScript (`@kyronixai/executer`)
```ts
import { KyronixExecuter } from "@kyronixai/executer";

const executor = new KyronixExecuter({ basePath: process.cwd() });

// Register custom tools matching tools.custom in agent.yml
executor.register("query_postgres", async ({ sql }) => {
  // Always validate read-only or scoped access here
  return JSON.stringify(await runReadOnlyQuery(sql));
});

// Gate sensitive commands
executor.onPermissionRequest(async (req) => {
  const approved = await askUserInUI(req.tool, req.args);
  return approved ? "allow_once" : "deny";
});

// Execute KML and stream step progress to UI
const results = await executor.executeWithSteps(kmlResponse, (step) => {
  updateTaskListUI(step);
});
```

### Go (`github.com/kyronixai/executor-go`)
```go
exec := executor.NewKyronixExecutor(workspaceDir)

exec.Register("raise_pull_request", func(ctx context.Context, args map[string]string) (string, error) {
    return createGitHubPR(ctx, args["title"], args["head"], args["base"])
})

exec.OnPermissionRequest(func(ctx context.Context, req executor.PermissionRequest) (executor.PermissionDecision, error) {
    return executor.PermissionAllowOnce, nil
})

exec.OnCommandOutput(func(chunk executor.CommandOutputChunk) {
    streamToTerminalUI(chunk)
})

results, err := exec.Execute(ctx, kmlResponse)
```

---

## 7. The 22 Built-in Executor Tools

Reference these exact names in `tools.inbuilt`:
- **Filesystem (11)**: `read_file`, `write_file`, `delete_file`, `move_file`, `copy_file`, `list_dir`, `create_dir`, `read_lines`, `modify_line_between`, `delete_line`, `write_in_between`
- **Terminal & Git (4)**: `terminal`, `git_clone`, `git_commit`, `git_branch`
- **HTTP & Browser (7)**: `http_request`, `open_browser`, `browser_snapshot`, `browser_click`, `browser_type`, `browser_screenshot`, `browser_read`

---

## 8. Pre-Ship Checklist for Kyronix Agents
1. `agent.yml` uses `tools.inbuilt` for built-ins and `tools.custom` only for custom handlers.
2. Every tool in `tools.custom` has a matching `executor.register(name, fn)` / `exec.Register(name, fn)` on the client.
3. `KYRONIX_API_KEY` stays strictly in `server/` environment variables.
4. `onPermissionRequest` is wired for `terminal` and destructive file operations.
5. `closeChat(sessionId)` is called on session teardown.
