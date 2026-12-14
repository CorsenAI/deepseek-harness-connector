# DeepSeek Harness Connector 0.1.1 — release notes

The text for the GitHub release `v0.1.1`, ready to paste. Hashes are those of the artifacts built
from the commit that adds this file; they hold for any later commit that leaves `extension/` and
`companion/` untouched, and `scripts/verify-package.mjs` refuses a build whose manifest does not
match the tree it was built from.

---

## DeepSeek Harness 0.3

DeepSeek Harness 0.3.0-rc.2 became npm `latest` on 2026-12-14. Connector 0.1.0 declares
`engines.dsh` `<0.3.0-0`, so DeepSeek Harness 0.3 refuses to install it. 0.1.1 is the same connector,
tested against the 0.3 line and declaring it: no behaviour changed, and no source file changed
except the declared range and the version constants.

| Artifact | What it is | SHA-256 | Bytes |
|---|---|---|---|
| `dsh-browser-connector-extension-0.1.1.zip` | The Chrome extension (Manifest V3) | `d018da15d14b5f0490da8ed52b973d62bada14bfa7410f879f990859830e36fc` | 72311 |
| `corsen-ai-dsh-browser-connector-0.1.1.tgz` | The companion: DeepSeek Harness plugin and local broker, the package `@corsen-ai/dsh-browser-connector` — served by this release, not by a package registry (ADR 0011) | `132366450b04dcf7542dad772ce71f849a9020421a43823a89d0f735df95585a` | 80071 |

`SHA256SUMS` and `release-manifest.json` accompany them.

### Install or update

```bash
dsh plugin --profile web add https://github.com/CorsenAI/deepseek-harness-connector/releases/download/v0.1.1/corsen-ai-dsh-browser-connector-0.1.1.tgz
```

The protocol version is still 1: the handshake compares protocol versions, not release versions,
and the end-to-end suite ran the 0.1.1 extension against a broker announcing 0.1.0.

### Compatibility

| DeepSeek Harness | State |
|---|---|
| `@deepseek-ai/dsh` 0.1.2-rc.1, 0.2.2-rc.1, 0.2.3-alpha.4, 0.3.0-alpha.1, 0.3.0-rc.1, 0.3.0-rc.2 (`latest` and `next` on 2026-12-14) | tested |
| later 0.3 releases | loads, with a notice that it is untested |
| the 0.4 line, its prereleases included | refused until tested — by DeepSeek Harness itself at installation (`engines.dsh`), and by the connector at load |

### Evidence

Run on Ubuntu 26.04 on 2026-12-14 (`docs/TEST-EVIDENCE.md`): 298 unit and protocol tests, 17 on the
shipped page module, 77 real-browser end-to-end cases (75 passed, 2 skipped, saying why), the released
pair and three live turns against each DeepSeek Harness version above, and the Linux installer suite
against 0.3.0-rc.2. macOS and Windows were not run by hand; the hosted lanes run there.

Unofficial community project by Corsen AI. Not affiliated with, endorsed by, or certified by
DeepSeek. MIT licence.
