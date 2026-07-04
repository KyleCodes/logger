# @kylecodes/logger

A structured logger with **implicit log context**: set `traceId`, `service`, or any scope IDs once at an entrypoint, and every log line inside that async call tree carries them automatically — no threading a logger through function signatures.

- **Implicit context via AsyncLocalStorage.** `runWithLogContext()` spans `await`s, callbacks, and everything downstream on Node/Bun. A browser fallback (synchronous scoping, no ALS) is selected automatically by bundlers.
- **One stateless singleton.** `logger` resolves its context, service, and level _per call_, so a single shared instance behaves correctly in every app, request, and test.
- **Structured records.** Ambient `context` and per-call `fields` stay distinct in the output; errors are captured as `{ name, message, stack }`.
- **Env-driven.** `LOG_LEVEL` is read per call (change it on a running process), `LOG_FORMAT` picks `json` or `pretty`, and the default is pretty on a TTY, JSON lines otherwise.
- **stdout is sacred.** Diagnostics go to **stderr**; stdout stays a clean data channel for your program's actual output (pipes, `--json` flags).

Zero dependencies. Plain ESM for Node ≥18, Bun, Deno, and browsers.

## Install

```sh
npm install @kylecodes/logger
# or
bun add @kylecodes/logger
```

## Usage

### Log with structured fields

```ts
import { logger } from "@kylecodes/logger";

logger.info("job claimed", { jobId, topic });
logger.warn("attachment has no id; skipping bytes", { messageId, filename });
logger.error("request failed", err); // captures name/message/stack
logger.error("sync failed", err, { syncJobId }); // error + fields
```

Output (JSON mode — one line per record):

```json
{
  "time": "2026-07-04T21:15:03.201Z",
  "level": "info",
  "msg": "job claimed",
  "context": { "service": "worker", "traceId": "6f9c…" },
  "fields": { "jobId": "42", "topic": "email.sync" }
}
```

### Establish context once per request (Express)

```ts
import { logger } from "@kylecodes/logger";
import { runWithLogContext } from "@kylecodes/logger/context";

app.use((_req, _res, next) => {
  runWithLogContext({ service: "api", traceId: crypto.randomUUID() }, next);
});

// …anywhere below, no logger passed around:
app.get("/users/:id", async (req, res) => {
  logger.info("loading user", { userId: req.params.id });
  // → context {service:"api", traceId:"…"} attached automatically
});
```

### …or once per CLI process

```ts
runWithLogContext({ service: "cli", traceId: crypto.randomUUID() }, () =>
  program.parseAsync(),
);
```

### Propagate a trace across an async boundary

Contexts nest (inner fields merge over outer), and `currentLogContext()` lets you carry a trace across process/queue boundaries:

```ts
import {
  currentLogContext,
  runWithLogContext,
} from "@kylecodes/logger/context";

// Producer: stamp the ambient traceId onto the job envelope.
await enqueue({ topic, payload, traceId: currentLogContext()?.traceId });

// Consumer: re-establish context per job — same trace, new scope ids.
await runWithLogContext(
  {
    service: "worker",
    traceId: job.traceId ?? crypto.randomUUID(),
    jobId: job.id,
  },
  () => handler(job.payload),
);
```

Every log line on both sides of the queue now shares one `traceId`.

### Configure with env vars

| Variable     | Values                        | Default                                                |
| ------------ | ----------------------------- | ------------------------------------------------------ |
| `LOG_LEVEL`  | `debug` `info` `warn` `error` | `info` — re-read per call, so it can change at runtime |
| `LOG_FORMAT` | `pretty` `json`               | pretty on a TTY, JSON lines otherwise                  |

In browser builds (Vite-style), `VITE_LOG_LEVEL` / `VITE_LOG_FORMAT` are read from `import.meta.env`.

### Custom loggers and transports

`createLogger()` is for tests and custom sinks; apps normally just import the singleton.

```ts
import { createLogger } from "@kylecodes/logger";
import type { LogRecord, Transport } from "@kylecodes/logger/types";

const memory: LogRecord[] = [];
const capture: Transport = { name: "capture", log: (r) => memory.push(r) };

const testLogger = createLogger({
  service: "my-service", // pins the service, overriding ambient context
  level: "debug", // pins the threshold, ignoring LOG_LEVEL
  transports: [capture],
});
```

### `logger.output()` — the data channel

For a CLI's _actual result_ (as opposed to diagnostics), `output()` writes raw text to stdout — never gated by level, never colored, never structured:

```ts
logger.info("fetched 3 accounts"); // stderr, structured
logger.output(JSON.stringify(accounts)); // stdout, raw — safe to pipe to jq
```

## Browser behavior

Bundlers resolve the `browser` condition automatically:

- Context becomes synchronous scoping (`runWithLogContext` restores after the synchronous portion of an async `fn` returns — the browser has no AsyncLocalStorage to span `await`s).
- Records go to `console.debug/info/warn/error` as single lines instead of stdio streams.

No configuration needed — the same imports work in both environments.

## Exports

| Subpath                                                                 | Contents                                                                               |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `@kylecodes/logger`                                                     | `logger`, `createLogger`, core types                                                   |
| `@kylecodes/logger/context`                                             | `runWithLogContext`, `currentLogContext`, `currentService`, `setService`, `LogContext` |
| `@kylecodes/logger/console-transport`                                   | `consoleTransport(opts)` — format/write/runtime injectable                             |
| `@kylecodes/logger/levels` · `/format` · `/env` · `/runtime` · `/types` | The underlying pieces, exported for reuse                                              |

## Development

```sh
bun install
bun run build   # tsc → dist/ (ESM + .d.ts + source maps)
bun test
```

## License

MIT
