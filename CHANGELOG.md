# Changelog

## 1.4.0

- Use the current Anthropic Messages option to keep later system instructions in supported Claude Platform on AWS conversations. Reviewed npm @ai-sdk/anthropic-aws 2.0.100 to 2.0.104. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Existing factories, auth modes and workspace headers remain source-compatible. A new minimum on the Anthropic module guarantees the documented shared request behavior.
