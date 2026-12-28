# Changelog

All notable changes to `blood-edict` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Because Blood is pre-alpha (`0.0.26`), breaking changes may occur before `1.0.0`.

## [0.0.3] - 2026-12-29

### Changed
- Tested with Blood `v0.0.26`; no source changes were needed.

## [0.0.2] - 2026-12-28

### Security
- **`edict`**: `Forbid` rules no longer fail open on malformed input. A wrong attribute type, or a path that fails `normalize_path` (relative, `..` escape, control bytes), now denies with `DenyKind.InvalidInput`. The same input can no longer satisfy a `Permit` through `NoneOf`.
- **`edict.mcp`**: Arrays, objects, floats, and out-of-range integers for keys in `arg_keys` are rejected (`ArgumentError.UnsupportedValue`) instead of being silently dropped.

### Fixed
- CI runs `blood pkg fetch` before `blood check`.

## [0.0.1] - 2026-12-27

### Added
- **`edict` (`core/`, `caps: []`)**:
  - Core entity/request/policy model (`Entity`, `Value`, `Attr`, `Principal`, `Resource`, `Request`, `RoleGraph`, `Matcher`, `Condition`, `Rule`, `PolicySet`) with `@derive(std.Json)` serialization.
  - Fail-closed evaluator (`evaluate`, `require`) with default deny, `Forbid` always wins, cycle-safe bounded role inheritance (`max_role_depth`), upfront condition depth checks (`max_condition_depth`), bounded attribute lookups (`MAX_ATTRS`), and secret-safe `Decision.reason` audit strings.
  - Pure lexical path containment (`normalize_path`, `is_path_under`) rejecting empty/relative paths, NUL/control bytes, backslashes, root escapes, and sibling-prefix spoofing.
  - Compile-time `service Authorizer` effect with `Authorizer.Static`, `Authorizer.DenyAll`, and `Authorizer.AllowAll` layers.
  - Static policy analyzer (`analyze`) reporting `DuplicateRuleId`, `RoleCycle`, `VacuousMatcher`, `OverbroadPermit`, and `ShadowedPermit`.
- **`edict.verify` (`verify/`, `caps: []`, `test_deps` only)**:
  - Finite `Universe` builder and `pkg/verify` `Model` adapter (`try_explore_policy`, `prove_invariants`) with counterexample decoding.
  - Invariants (`CrossTenantIsolation`, `RoleNeverAllowed`, `RoleUnlessNeverAllowed`, `ForbidAlwaysWins`, `NoPathEscape`) and domain-agnostic algebra fuzzer (`check_policy_algebra`).
- **`edict.mcp` (`mcp/`, `caps: []`)**:
  - Strict RFC 8259 JSON object validator rejecting malformed JSON, non-object payloads, trailing data, duplicate top-level keys, and oversized field counts fail-closed.
  - Converters (`request_from_tool_call`, `request_from_resource_read`, `request_from_prompt_get`), gates (`gate_tool_call`, `enforce_tool_call`), and `read_only_workspace_policy`.
- **`edict.http` (`http/`)**:
  - `validate_http_path` rejecting invalid UTF-8, NUL/control bytes, backslashes, malformed `%` escapes, and percent-encoded `%00`/`%2e`/`%2f`/`%5c`.
  - `PrincipalResolver`, `ResourceResolver` (`RouteOnly`, `TrustedTenantHeader`), `request_from_http`, `enforce_request`, and `layer Guard: http.App`.
- **`examples/saas_authz`**:
  - Runnable end-to-end CLI example in a separate workspace member (`.Stdio` kept out of library packages).
- **Documentation**:
  - `README.md`, `AGENTS.md`, `LICENSE` (MIT), and initial architecture plan in `docs/plans/2026-12-27-blood-edict-plan.md`.
