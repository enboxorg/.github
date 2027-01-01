<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/enboxorg/.github/main/profile/enbox-mark-dark.svg">
    <img alt="Enbox" src="https://raw.githubusercontent.com/enboxorg/.github/main/profile/enbox-mark-light.svg" width="56">
  </picture>
</p>

<h1 align="center">en<strong>b</strong>ox</h1>

<p align="center">
  Personal data stores, wallets, and SDKs built on <a href="https://dwn-spec.enbox.id">Decentralized Web Nodes</a> and DIDs.
</p>

<p align="center">
  <a href="https://enbox.id">Docs</a> &middot;
  <a href="https://enbox.id/docs/quickstart">Quickstart</a> &middot;
  <a href="https://demo-dapp.enbox.id">Live Demo</a> &middot;
  <a href="https://dev-wallet.enbox.id">Dev Wallet</a> &middot;
  <a href="https://enbox.id/AGENTS.md">AGENTS.md</a>
</p>

---

Enbox is an open-source stack for building local-first apps on Decentralized Web Nodes (DWNs). Apps define typed record schemas and access rules as portable modules. Users keep their DIDs and keys in a wallet, grant scoped permissions to apps, and sync encrypted records across DWNs they choose.

Start with the [5-minute quickstart](https://enbox.id/docs/quickstart), try the [live Tasks demo](https://demo-dapp.enbox.id) with the free no-invite [dev wallet](https://dev-wallet.enbox.id), or point an AI coding agent at [enbox.id/AGENTS.md](https://enbox.id/AGENTS.md).

> [!NOTE]
> Enbox is an active research preview. APIs, wire formats, and hosted preview nodes are still changing, and the codebase has not had an external security audit.

### Core SDKs & Runtime

| Repository | Description |
| --- | --- |
| [enbox](https://github.com/enboxorg/enbox) | TypeScript monorepo: `@enbox/browser`, `@enbox/api`, `@enbox/auth`, `@enbox/agent`, `@enbox/dwn-sdk-js`, `@enbox/dwn-server`, and `@enbox/cli` |
| [enbox-react](https://github.com/enboxorg/enbox-react) | React provider, hooks, and `@enbox/create-dapp` starter generator |
| [enbox-rust-core](https://github.com/enboxorg/enbox-rust-core) | Native Rust DWN, sync engine, agent vault, and UniFFI bindings |
| [enbox-crdt](https://github.com/enboxorg/enbox-crdt) | Cross-language CRDT sync envelope and `CollabDoc` API for collaborative records |
| [enbox-contexts](https://github.com/enboxorg/enbox-contexts) | Shared contexts, invitations, membership, and following for Enbox apps |

### Wallet & Demo

| Repository | Description |
| --- | --- |
| [web-wallet](https://github.com/enboxorg/web-wallet) | Browser wallet for managing DIDs, profiles, modules, and app grants ([dev-wallet.enbox.id](https://dev-wallet.enbox.id)) |
| [dapp-demo](https://github.com/enboxorg/dapp-demo) | Live local-first Tasks demo app ([demo-dapp.enbox.id](https://demo-dapp.enbox.id)) |

### Specifications & Knowledge

| Repository | Spec | Description |
| --- | --- | --- |
| [dwn-spec](https://github.com/enboxorg/dwn-spec) | [dwn-spec.enbox.id](https://dwn-spec.enbox.id) | Core Decentralized Web Node messages, modules, permissions, and encryption |
| [dwn-transport-spec](https://github.com/enboxorg/dwn-transport-spec) | [dwn-transport-spec.enbox.id](https://dwn-transport-spec.enbox.id) | HTTP, WebSocket, JSON-RPC wire format, REST API, and tenant registration |
| [dwn-sync-spec](https://github.com/enboxorg/dwn-sync-spec) | [dwn-sync-spec.enbox.id](https://dwn-sync-spec.enbox.id) | Multi-node replication, fingerprints, replicated admission, and shared-context sync |
| [connect-spec](https://github.com/enboxorg/connect-spec) | [connect-spec.enbox.id](https://connect-spec.enbox.id) | Wallet-to-application delegation handshake, relay SAS verification, and grant provisioning |
| [knowledge](https://github.com/enboxorg/knowledge) | — | Engineering notes, invariants, and architecture documentation |
