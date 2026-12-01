# PinableDesktop compatibility packaging

The CodeGraph source, viewer, databases, MCP, and npm metadata are unmodified
from upstream `v1.6.7` (`1dd70eb2f9987e2110f8962557f467f6107a94ae`).
Pinable themes, translations, star maps, G6 and the fork-only analysis
workbench are not carried forward.

Only Desktop's existing distribution contract is retained: the six platform
bundles, the launcher and verified runtime manifest. Desktop's current
installer cannot consume the upstream ZIP or tarball directly. Do not run the
upstream GitHub publishing or Pages workflows on this fork.

The upstream version is now newer than the currently published Pinable 1.6.5
runtime. Publication remains disabled for this source sync. Keep the current
stable runtime until the six Desktop-format bundles and the Desktop upgrade
from the installed 1.6.5 runtime have been verified. Existing release assets
must not be retagged or removed.

For a migration smoke test, first index a disposable source tree, then check
`init`, `ui --no-open` on loopback and `serve --mcp`. Do not remove a user's
existing index automatically. Verify migration against a copy or request a
rebuild from source if needed.
