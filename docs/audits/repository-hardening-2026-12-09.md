# Z.ai repository hardening

## Provider and package verification

Default branch baseline `ab07dc8966b6ef14bbdc03badf71471827f15967`. Verified implementation `4ead94d29f1ba84b348b203bf7cba5bd9048e46a`. Reviewed native GLM chat and reasoning metadata, SDK chat and stream hooks, public shims, fixtures, example, manifest and release scripts.

The native request boundary now handles an injected transport that returns a dictionary instead of a Result. The new fixture previously failed to access a usable response.

The manifest now pins AI SDK to `2295433e185e117106c9c90a1e10b5eba937955a`, the peeled GitHub commit of v1.1.0. This keeps the same dependency content if a tag moves. A fresh local Kennel consumer installed and validated the package, used that exact SDK commit in its lockfile, and passed the installed consumer smoke (2/2). The installed manifest and native source matched the verified checkout.

The provider validates HTTPS, credentials and transport responses, disables redirects and caps native response size. Error and success fixtures cover redaction. Stream parsing is buffered and tool fragment indexes are bounded. Provider driver hooks are pure and leave prompt assembly and retry policy to the caller or SDK. There is no local state, worker queue, MCP server or generated output. Public entry points, tool metadata and provider options retain their existing contracts. No performance improvement is claimed.

`bash scripts/release_quality_gate.sh` passed 15 tests and the VM smoke on Kujo 1.4.0 and 1.10.0 using the exact SDK source at the manifest pin. `git diff --check` passed. The changes were verified offline and through local package installation. Live requests and publication of a new public tag were outside this pass.
