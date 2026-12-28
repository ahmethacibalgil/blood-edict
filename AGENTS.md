# blood-edict — Agent Integration Guide

Pure-Blood, fail-closed, `pkg/verify`-checked authorization & policy engine for Blood `v0.0.26`.

## Workspace Layout

- `core/` -> package `edict` (`caps: []`, zero external deps, zero FFI)
- `verify/` -> package `edict.verify` (`caps: []`, depends on `edict` + first-party `verify`; add to `test_deps` only)
- `mcp/` -> package `edict.mcp` (`caps: []`, depends on `edict` + first-party `mcp`)
- `http/` -> package `edict.http` (depends on `edict` + first-party `http`)
- `examples/saas_authz/` -> standalone runnable CLI example (separate workspace member so `caps: [.Stdio]` stays out of library packages)

## Adding to a Blood Project

Core only (`caps: []`, zero grants required):

```blood
Dep { name: "edict", source: .Git { url: "https://github.com/ahmethacibalgil/blood-edict.git", tag: "v0.0.3", path: "core" } }
```

Test-only finite-universe policy checking (`test_deps`):

```blood
Dep { name: "edict.verify", source: .Git { url: "https://github.com/ahmethacibalgil/blood-edict.git", tag: "v0.0.3", path: "verify" } }
```

Optional MCP gate (`caps: []`, zero grants):

```blood
Dep { name: "edict.mcp", source: .Git { url: "https://github.com/ahmethacibalgil/blood-edict.git", tag: "v0.0.3", path: "mcp" } }
```

Optional HTTP Guard (requires matching `caps` ceiling and transitive `workspace.blood` `grants` for `http` -> `schedule`/`tls`/`tls.io`):

```blood
Dep { name: "edict.http", source: .Git { url: "https://github.com/ahmethacibalgil/blood-edict.git", tag: "v0.0.3", path: "http" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
```

## Key Invariants

- Never widen `caps` on `core/`, `verify/`, or `mcp/` — all three must stay `caps: []`.
- Never use `source: .Path { ... }` for sibling deps inside `verify/`, `mcp/`, or `http/`; always use `Dep { name: "edict" }` so external `.Git` consumers lock cleanly.
- Never use unseeded `std.Map` for untrusted per-request attributes; keep bounded `Vec<Attr>` lookups (`MAX_ATTRS`) and fail closed (`LimitExceeded`) when exceeded.
- Never interpolate attribute values into `Decision.reason` or error strings.
- Never trust client-supplied HTTP headers for `resource.tenant` unless explicitly behind a stripping gateway (`ResourceResolver.TrustedTenantHeader`).
- All limit checks (`MAX_ATTRS`, `max_condition_depth`, `max_role_depth`), malformed/duplicate-key MCP JSON, and invalid UTF-8 / percent-encoded traversal HTTP paths must fail closed (`Deny`).
- Finish gate: `blood check && blood test && blood lint` must exit `0` with `0 lint findings`, and external `.Git` consumer lock + test must pass.
