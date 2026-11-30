<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/enboxorg/.github/main/profile/enbox-mark-dark.svg">
    <img alt="Enbox" src="https://raw.githubusercontent.com/enboxorg/.github/main/profile/enbox-mark-light.svg" width="56">
  </picture>
</p>

<h1 align="center">en<strong>b</strong>ox</h1>

<p align="center">
  Personal data stores, wallets, and SDKs built on <a href="https://identity.foundation/decentralized-web-node/spec/">Decentralized Web Nodes</a> and DIDs.
</p>

<p align="center">
  <a href="https://enbox-docs.pages.dev">Docs</a> &middot;
  <a href="https://wallet.enbox.id">Web Wallet</a> &middot;
  <a href="https://github.com/enboxorg/enbox">SDK &amp; Server</a> &middot;
  <a href="https://www.npmjs.com/package/@enbox/api">npm</a>
</p>

---

Enbox is an open-source stack for building apps on Decentralized Web Nodes (DWNs). Apps define typed record schemas and access rules as portable modules. Users keep their DIDs and keys in a wallet, grant scoped permissions to apps, and sync encrypted records across DWNs they choose.

> [!NOTE]
> Enbox is an active research preview. APIs, wire formats, and hosted preview nodes are still changing, and the codebase has not had an external security audit.

### Core SDKs & Runtime

| Repository | Description |
| --- | --- |
| [enbox](https://github.com/enboxorg/enbox) | TypeScript monorepo: `@enbox/api`, `@enbox/auth`, `@enbox/agent`, `@enbox/browser`, `@enbox/dwn-sdk-js`, `@enbox/dwn-server`, and CLI |
| [enbox-rust-core](https://github.com/enboxorg/enbox-rust-core) | Native Rust DWN, sync engine, agent vault, and UniFFI bindings for mobile and desktop |
| [enbox-react](https://github.com/enboxorg/enbox-react) | React hooks and providers for wallet connections and live records |
| [enbox-go](https://github.com/enboxorg/enbox-go) | Go libraries for DWNs, DIDs, and cryptography |
| [enbox-crdt](https://github.com/enboxorg/enbox-crdt) | Cross-language CRDT sync envelope and `CollabDoc` API for collaborative records |
| [enbox-contexts](https://github.com/enboxorg/enbox-contexts) | Shared contexts, invitations, membership, and following for Enbox apps |

### Wallets

| Repository | Description |
| --- | --- |
| [web-wallet](https://github.com/enboxorg/web-wallet) | Browser wallet for managing DIDs, profiles, modules, storage credits, and app grants ([wallet.enbox.id](https://wallet.enbox.id)) |
| [mobile](https://github.com/enboxorg/mobile) | Native iOS and Android wallet |

### Specifications & Tooling

| Repository | Description |
| --- | --- |
| [dwn-transport-spec](https://github.com/enboxorg/dwn-transport-spec) | DWN HTTP, WebSocket, JSON-RPC, sync, and tenant registration specification |
| [web5-connect-spec](https://github.com/enboxorg/web5-connect-spec) | SIOPv2-based wallet-to-app connection and delegated DID permissions specification |
| [enbox-lab](https://github.com/enboxorg/enbox-lab) | Local network lab for running isolated Enbox environments |
| [knowledge](https://github.com/enboxorg/knowledge) | Engineering notes and architecture docs for DWN and Enbox |

### Apps & Experiments

[gitd](https://github.com/enboxorg/gitd) (git forge) &middot; [meshd](https://github.com/enboxorg/meshd) (WireGuard mesh coordinator) &middot; [memoryd](https://github.com/enboxorg/memoryd) (AI memory layer &amp; MCP server) &middot; [mutinyd](https://github.com/enboxorg/mutinyd) (Lightning wallet) &middot; [nutsd](https://github.com/enboxorg/nutsd) (Cashu ecash wallet)
