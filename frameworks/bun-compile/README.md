# bun-compile

The [bun](../bun/) entry's `server.ts`, unchanged, built ahead of time into one standalone
executable with Bun 1.5's `bun build --compile --aot`. Everything the bun entry measures is still
`Bun.serve`; what changes is how the code gets to the runtime. Read the two side by side to see what
`--compile --aot` buys over `bun run`.

## Stack

- **Language:** TypeScript
- **Runtime:** [Bun](https://github.com/oven-sh/bun) 1.5.0, embedded in the executable
- **Framework:** none, `Bun.serve` from the standard library
- **Build:** two stages. `oven/bun:${BUN_VERSION}` (default `1.5.0`) runs
  `bun build --compile --aot --outfile=/out/server ./server.ts`; the runtime stage is
  `debian:trixie-slim` (the same Debian as the `oven/bun` images) with the executable and
  `entrypoint.sh` only - no bun CLI, no TypeScript source, no `node_modules`.

## How it differs from bun

| | bun | bun-compile |
|---|---|---|
| Start | `bun run /app/server.ts`: transpile and JIT at start | `/app/server`: one executable |
| JS execution | JavaScriptCore's tiers, warming up under load | `--aot`: compiled to machine code at build time |
| Runtime image | `oven/bun` | `debian:trixie-slim` |
| `.env` / `bunfig.toml` autoload | yes | off (the `--aot` default) |

Listeners, endpoints and every behaviour note are the bun entry's - see its [README](../bun/README.md).
`server.ts` is a copy of that file and should stay one: a change there belongs here too, so the two
entries keep measuring the same code.

## Notes

- `mode` is `tuned`: `--aot` is marked experimental in Bun 1.5.0, and the Standard rules leave
  experimental options to Tuned entries. The code is the bun entry's, unchanged. `bun build --compile --aot --explain ./server.ts`
  lists the lines the compiler could not specialize (the `dataset` reads in `/json`, the
  `Headers.forEach` in `/spec/headers`, the rows in `/fortunes`). They are left as the bun entry
  has them on purpose, so the comparison stays the same source with a different build.
- `--bytecode` is the other ahead-of-time option of `--compile`. It needs `--format=esm` here,
  because the default `cjs` format refuses the top-level `await` that reads the dataset and the
  certificates. On a 1-core local smoke run (`wrk`, 64 connections, `/baseline11`) it came in
  between `bun run` and `--aot`, so `--aot` is the one this entry ships.
- The executable carries the full runtime, so `Bun.SQL`, `Bun.RedisClient`, `Bun.gzipSync`, TLS,
  `http2: true` and `http3: true` all behave as in the bun entry. `--trim`, which strips the APIs the
  code never calls, is left off: the entry uses enough of them that it saves little, and it is
  experimental too.
