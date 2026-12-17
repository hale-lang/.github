<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/hale-lang/hale/raw/main/assets/readme/banner-dark.png">
    <img src="https://github.com/hale-lang/hale/raw/main/assets/readme/banner-light.png" alt="Hale" width="100%">
  </picture>
</p>

<h3 align="center">Less language. More compiler.</h3>

<p align="center">
  One language from a five-line script to a dynamic distributed system.
</p>

<p align="center">
  <a href="https://hale-lang.org"><b>hale-lang.org</b></a> ·
  <a href="https://hale-lang.org/docs">Guide</a> ·
  <a href="https://hale-lang.org/articles">Articles</a> ·
  <a href="https://hale-lang.org/examples">Examples</a> ·
  <a href="https://hale-lang.org/playground">Playground</a> ·
  <a href="https://hale-lang.org/packages">Packages</a> ·
  <a href="https://discord.gg/tDKZM8s3Qm">Discord</a>
</p>

Hale is a compiled, general-purpose native language built on LLVM. Every
piece of state has one owner, and components talk only over declared, typed
message channels. That shape lets the compiler verify a program's
architecture, effects, budgets, and temporal laws the way it checks its
types — with no garbage collector, no borrow checker, no locks, and no data
races.

## Start here

- **Install it** (ML-DSA-65 signed releases — [keys](https://hale-lang.org/keys)):
  `curl -fsSL https://hale-lang.org/install.sh | sh`
- **Read the guide** at [hale-lang.org/docs](https://hale-lang.org/docs) or the
  technical write-ups at [hale-lang.org/articles](https://hale-lang.org/articles).
- **Run examples in the browser** (precompiled to WebAssembly) in the
  [playground](https://hale-lang.org/playground).
- **Join the conversation** on [Discord](https://discord.gg/tDKZM8s3Qm).

## Built in Hale

| Repository | What it is |
|---|---|
| [voice](https://github.com/hale-lang/voice) | Distributed inference gateway: one OpenAI-compatible endpoint over local GPUs and hosted providers, with routing, projects, budgets, and rate limits |
| [wand](https://github.com/hale-lang/wand) | Terminal coding harness: headless agent and attachable screen, role-based model routing, typed tool surfaces, and compiler-checked laws |
| [depot](https://github.com/hale-lang/depot) | Distributed object storage: control-plane gateway and per-host storage nodes across vendor-neutral tiers (`Local`, `Mount`, `Object`), joined by single-use presigned URLs |

## Language & tooling

| Repository | What it holds |
|---|---|
| [hale](https://github.com/hale-lang/hale) | The language: compiler, runtime, standard library, LSP, spec, and guide |
| [pond](https://github.com/hale-lang/pond) | Contributed libraries: HTTP, SQLite, WebSocket, routing, LLM agents, metrics, and terminal UI |
| [vscode-hale](https://github.com/hale-lang/vscode-hale) | VS Code extension: LSP diagnostics, cursor-following guide, and live topology, bus, effect, and law views |
| [hale-lang.org](https://github.com/hale-lang/hale-lang.org) | Website, guide, technical articles, examples, and release signing keys |
| [tree-sitter-hale](https://github.com/hale-lang/tree-sitter-hale) | Tree-sitter grammar for editors and syntax highlighting |
| [hlhub](https://github.com/hale-lang/hlhub) | Browser extension for Hale syntax highlighting on github.com, compiled from Hale to WebAssembly |
| [bench](https://github.com/hale-lang/bench) | Benchmarks, cross-language comparison grid, and reproduction instructions |
| [papers](https://github.com/hale-lang/papers) | Two papers on capacity-allocation bounds in coordinated systems |

## Status

Hale is in prerelease. Syntax and artifact formats still evolve between
releases, so pin a version if you depend on anything.

## License

Apache 2.0 across the organization unless a repository says otherwise.
