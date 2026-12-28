# Vena Core

This repository has one purpose. Build a complete, independent SimpleX client SDK in Blood. Read [README.md](README.md) and [the compatibility plan](docs/compatibility.md) first. Check `git status -sb --untracked-files=all` before editing and preserve any work in progress.

- The Blood package and namespace are `vena_core`. Keep the engine and SDK logic in Blood. The official Python package and native SimpleX core are comparison tools only. Keep them out of the runtime and default tests.
- Keep UI, moderation policy, hosting administration and relay server implementations out of this repository. Client operations for those services belong in the SDK where supported.
- Keep protocol behavior separate from command formatting. Use established cryptographic libraries for primitives. Document the purpose and scope of native dependencies.
- Use disposable profiles and isolated relays for integration checks. Keep private keys, invitations, message content, credentials and user databases out of this repository. Never open an existing personal or bot profile for testing.
- Run `blood test --engine native`, `blood check` and `blood lint` for source changes. Report offline results, peer observations and performance measurements separately. Compare identical workloads before making speed or memory claims.
- Update the compatibility evidence when behavior changes. Version new reference inventories separately. Do not count a declaration or an accepted command as a working feature.
