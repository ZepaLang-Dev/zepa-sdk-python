# Changelog

## 0.3.0 — Unreleased (pending publish, as of 2026-12-31)

- Requires/downloads Zepa v2.14.0 (Linux + Windows; macOS pending).
- New CLI surface: pkg search/info/outdated/update/doctor, web, db, new.

## 0.2.0
- Renamed Zap → Zepa: package `zepa-sdk`, import `zepa_sdk`,
  `ZepaClient`/`ZepaCliError`, default binary `zepa` (`.zp` unchanged).
- `binary_args` prefix argv (parity with the JS SDK).
- AI-agent ToolRegistry: deny-by-default grants, schema errors,
  timeout/retry, audit v1, replay.
- Client: test/build/init/add/remove/clean.

## 0.1.0
- check/run/fmt/lint/doctor/version, legacy + schema-v1 parsing.
