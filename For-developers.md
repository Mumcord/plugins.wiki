# For developers

Plugins are written in **Rust** and compiled to **WebAssembly** (component model, interface `mumcord:plugin@1.0.0`).

## Quick start

```sh
cargo install mumcord-plugin
mumcord-plugin new my-plugin
cd my-plugin
mumcord-plugin build
mumcord-plugin test
```

The `mumcord-plugin` tool creates a plugin from the template, builds it reproducibly, checks it, runs test scenarios against a mock host and serves a local registry. To try your plugin, switch on Developer mode in Settings > Advanced and load it from the Developer tab in Settings > Plugins.

## Docs

- [Getting started](https://mumcord.github.io/plugins/docs/getting-started/)
- Detailed pages for the API, manifest, permissions, building, testing and publishing are in the [docs site](https://mumcord.github.io/plugins/docs/).
- Source: [Mumcord/plugins](https://github.com/Mumcord/plugins)
- Crates: [`mumcord-plugin`](https://crates.io/crates/mumcord-plugin) (command-line tool) and [`mumcord-plugin-sdk`](https://crates.io/crates/mumcord-plugin-sdk) (SDK)

## Publishing

Open a pull request in Mumcord/plugins adding `plugins/<id>/`. It needs one maintainer approval and green CI. Rules: OSI-approved licence, reproducible build, no ads, tracking, payments or loot boxes. You can also run your own plugin repository; users add it in Settings > Plugins.

## Licences

Official plugins: AGPL-3.0. Template, docs and SDK: Apache-2.0.
