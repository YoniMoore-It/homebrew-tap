# SECURITY.md — homebrew-tap

> Posture audit tracker (maintained by the `security-hardening` skill). Findings land here, remediations are logged, never overwrite — merge.

**Intended posture:** Public Homebrew tap — Formula and Cask for `sleeper-manager` · **Prod:** https://github.com/yonimoore-it/homebrew-tap · **Stack:** Ruby (Homebrew DSL) only; no server-side code.

**Last audit:** 2026-12-15 · **Scope of run:** own asset, read-only / non-destructive static analysis.

---

## Open Findings

| ID | Sev | Category | Location (file:line or URL) | Finding | Fix | Status |
|----|-----|----------|------------------------------|---------|-----|--------|
| HB-01 | Medium | Input/deps (supply chain) | `Formula/sleeper-manager.rb:72` — `curl -fL# "$MCP_URL" -o "$MCP_BIN"` | The MCP binary (`sleeper-mcp`, ~95 MB) is downloaded at runtime from `https://artifacts.darthworks.io/sleeper/sleeper-mcp` with no checksum verification. Any compromise of `artifacts.darthworks.io` (or a MitM attack circumventing TLS) could deliver a malicious binary. The host formula (`sha256`) only covers the source tarball, not this post-install artifact. | Publish a companion `sleeper-mcp.sha256` file alongside each binary release and verify it inside the `start` wrapper: `echo "<expected_hash>  $MCP_BIN" | sha256sum -c`. Pin the expected hash per Formula version and update it on each release. | open |

---

## Confirmed Secure

- 2026-12-15 — **Formula source download has `sha256` checksum.** `Formula/sleeper-manager.rb:4` and `Casks/sleeper-manager.rb:3` both specify `sha256` for the downloaded archive — Homebrew verifies these before installation. ✓
- 2026-12-15 — **Downloads use HTTPS.** Both the Formula URL (`https://sleeper.darthworks.io/downloads/...`) and the runtime MCP URL (`https://artifacts.darthworks.io/...`) use HTTPS; no plaintext download. ✓
- 2026-12-15 — **No secrets in Formula.** No API keys, tokens, or credentials appear in either `.rb` file; no hardcoded credentials that would be installed on user systems. ✓
- 2026-12-15 — **No `shell=true`-equivalent with user data.** The bash wrapper in the Formula uses only fixed variables and hardcoded paths; no user-supplied strings are interpolated into shell commands unsanitized. ✓
- 2026-12-15 — **Cask uses standard `app` stanza.** The `.app` bundle is extracted from a checksum-verified zip; no post-install scripts execute arbitrary network requests. ✓

---

## Untested / Needs Setup

- Live install test not performed. Verify that `brew install yonimoore-it/homebrew-tap/sleeper-manager` installs cleanly and the wrapper script behaves as expected before next release.

---

## Remediation Log

| Date | ID | What changed | Verified |
|------|----|--------------|----------|
| — | — | — | — |
