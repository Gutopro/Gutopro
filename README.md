<h1 align="center">Nicholas (Guto) Igber</h1>
<p align="center">
  <b>Documentation engineer for Web3 &amp; developer tools</b><br/>
  I write the docs developers need, and I build the tooling that keeps them correct.
</p>
<p align="center">
  <a href="https://nickigber.com">nickigber.com</a> ·
  <a href="https://www.linkedin.com/in/ngutor-igber-8129b042a">LinkedIn</a> ·
  <a href="https://x.com/Godson_Kpp">X @Godson_Kpp</a> ·
  Abuja, Nigeria
</p>

---

### What I do

- **Docs-as-code tooling**: CI checks, linters, and automation that catch stale docs before readers do
- **Developer documentation**: tutorials, guides, and troubleshooting for SDKs, smart contracts, and CLIs
- **Full-stack engineering**: TypeScript, React, NestJS, Django. I build the things I document.

Most of my work is on the **[Midnight Network](https://midnight.network)** (privacy-preserving smart contracts in Compact) and **Stellar / Soroban**.

---

### Featured project

**[docs-drift](https://github.com/Gutopro/docs-drift-checker)**: a zero-dependency CLI and GitHub Action that catches documentation drift.
It checks every verifiable claim in a docs site against its source of truth: the npm registry for package names and versions, the filesystem for links, and the real compiler for Compact code samples.
On the Midnight docs it found links that the release sync had silently broken, a class of bug the existing per-PR link check can't see. Fix: [midnight-docs #1753](https://github.com/midnightntwrk/midnight-docs/pull/1753).

`Node.js` · `GitHub Actions` · `npm registry API` · `Markdown/MDX parsing` · `Compact`

---

### Documentation work

| Contribution | What it did |
|---|---|
| [midnight-docs #593](https://github.com/midnightntwrk/midnight-docs/pull/593) | NixOS troubleshooting guide for the Compact toolchain ✅ merged |
| [midnight-docs #1753](https://github.com/midnightntwrk/midnight-docs/pull/1753) | Fixed standard library links broken by the Compact docs sync, and patched the sync so it can't recur 🔄 open |
| [midnight-docs #1239](https://github.com/midnightntwrk/midnight-docs/pull/1239) | Moved the Wallet SDK guide off a deprecated npm scope ✅ merged |
| [metal3-docs #351](https://github.com/metal3-io/metal3-docs/pull/351) | Fixed the bare-metal operator installation link ✅ merged |
| [acbu-backend #196](https://github.com/Pi-Defi-world/acbu-backend/pull/196) | Fixed README references ✅ merged |
| **The Providers guide** (DEV, Midnight Aliit Fellowship) | All seven slots of the `MidnightProviders` interface, explained and revised after expert review |
| **WSL2 setup guide** (DEV, Midnight Aliit Fellowship) | Setting up a Midnight dev environment on Windows |

---

### Building on Midnight

| Project | |
|---|---|
| [Nightroom](https://github.com/Gutopro/nightroom) | Private room-rental dApp: seven Compact circuits and a dual commitment scheme. Listed in [midnight-awesome-dapps](https://github.com/midnightntwrk/midnight-awesome-dapps/pull/138) |
| [BrowseMe](https://github.com/Gutopro/BrowseMe) | Matches businesses with investors privately: Lace wallet, investor gating, handshake flow |

---

### Open source engineering

**28 merged pull requests across 23 repositories.** Selected:

| PR | Area |
|---|---|
| [GoodDollar/GoodProtocolUI #631](https://github.com/GoodDollar/GoodProtocolUI/pull/631) | GoodBridge page (React) |
| [petChain-Frontend #237](https://github.com/DogStark/petChain-Frontend/pull/237) | Docker + Kubernetes containerisation |
| [stellabill-backend #149](https://github.com/Stellabill/stellabill-backend/pull/149) · [#151](https://github.com/Stellabill/stellabill-backend/pull/151) | HMAC-chained audit logging; JWKS cache rotation |
| [quicklendx-protocol #1252](https://github.com/QuickLendX/quicklendx-protocol/pull/1252) | Exponential-backoff retries before webhook dead-lettering |
| [Credence-Contracts #458](https://github.com/CredenceOrg/Credence-Contracts/pull/458) | Two-step timelocked admin transfer (Soroban) |
| [stellar-bounty-board #36](https://github.com/ritik4ever/stellar-bounty-board/pull/36) · [#58](https://github.com/ritik4ever/stellar-bounty-board/pull/58) | Rate limiting on write endpoints; API pagination |

---

### Toolbox

```text
Docs       Docusaurus · MDX · Diátaxis · docs-as-code · GitHub Actions
Languages  TypeScript · JavaScript · Python · Compact · Rust (Soroban)
Web        React · Next.js · NestJS · Django · Supabase
Infra      Docker · Kubernetes · Linux / WSL2 / NixOS
```

<sub>Open to documentation engineering, technical writing, and developer experience roles, and to freelance docs work for dev-tool and Web3 teams.</sub>
