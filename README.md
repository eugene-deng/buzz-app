# Goose nativeCall: native proof (AIDA-2878)

Evidence for the PR "eugenedeng: Register Goose tool calls as native agent calls".

These videos were recorded on a macOS Blox workstation with `buzz-macos-validation`. The setup:
- A packaged debug build of Buzz.
- A local relay, a disposable identity, and the bundled Goose (`goose-acp`) running Anthropic `claude-sonnet-5-5`.
- A small test plugin, `dev.bmv.opprobe`, that has two operation-backed tools:
  - `bmv_op_probe` resolves and checks its operation proof.
  - `bmv_op_hold` keeps checking until the check throws.

## This branch: `goose-op-fix.gif`

1. The agent calls `bmv_op_probe`. The plugin logs `op:ok`, and the agent replies `OPRESULT ... BMV-OP-OK`.
2. The agent calls `bmv_op_hold`, and the tester clicks Stop. The plugin logs `op:revoked` with "The turn has ended".

The run passed twice (nonces 949f42 and 6580ae).

![fix](goose-op-fix.gif)

## main (baseline): `goose-op-main.gif`

The same Goose call is refused before the plugin runs. The agent replies `OPERROR This operation requires an active native agent call`, and the plugin logs no operation event after it loads.

![main](goose-op-main.gif)
