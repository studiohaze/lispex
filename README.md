# Lispex

Lispex is a language for writing business rules, such as a publisher's typesetting rules. Rule evaluation has no ambient access to files or the network. For deterministic evaluation, keep the rule, input, evaluator and resource limits fixed. Use the native embedding route with explicit limits for untrusted rules.

[Website](https://www.lispex.com) · [Downloads](https://www.lispex.com/en/downloads) · [Documentation](https://www.lispex.com/en/docs) · [Playground](https://www.lispex.com/en/play)

## About this repository

The home of Lispex is lispex.com. Releases, documentation and support are all there, and the site does not link to this repository.

This repository published the release files and license notices for Lispex 1.21. Lispex 2.0 and later do not use it. The installers and the npm package have always downloaded Lispex from lispex.com, and the 1.21 files and notices are there as well.

The repository stays available as the record of the 1.21 line. It is read-only and takes no new issues or pull requests. Please send questions and bug reports to support@lispex.com.

## Lispex 1.21

Install the npm CLI with Node.js 18 or later.

```sh
npm install -g lispex@1.21.3
lispex --version
```

Native executables for Linux x86_64 and aarch64, macOS Intel and Apple silicon, and Windows x86_64 are on the [1.21 download page](https://www.lispex.com/v1.21/en/downloads). Compare the downloaded executable with [SHA256SUMS](https://www.lispex.com/dl/v1.21.3/SHA256SUMS) before running it. The checksum identifies the downloaded bytes, not independent publisher authentication or source reproduction.

Both the native CLI and the npm CLI run source files. Choose native for the language server, bounded embedding and the native compilation and engine commands. [Native and npm CLI](https://www.lispex.com/v1.21/en/docs/reference/cli) lists the supported commands in each distribution. Start with [First Program](https://www.lispex.com/v1.21/en/docs/getting-started). Syntax highlighting is available for [VS Code](https://github.com/studiohaze/vscode-lispex), [Tree-sitter](https://github.com/studiohaze/tree-sitter-lispex), [highlight.js](https://github.com/studiohaze/highlightjs-lispex), [Prism](https://github.com/studiohaze/prism-studiohaze), [Pygments](https://github.com/studiohaze/pygments-topaz-lispex) and [Rouge](https://github.com/studiohaze/rouge-studiohaze).

### Choose an evaluation route

Use the Interpreter and full-profile VM for trusted rule source. They do not meter all guest-controlled work or logical allocation. For untrusted rules, use the native `lispex embed` route with the import-free WASM evaluator, its specified language profile and preparation and evaluation limits. A host deadline or process termination is an operational failure, not a deterministic rule result. Choose the appropriate route and enforce application-level resource limits. See [Choosing a runtime](https://www.lispex.com/v1.21/en/docs/guides/choosing-runtime) and [Bounded embedding](https://www.lispex.com/v1.21/en/docs/guides/bounded-embedding).

Topaz 5.21 has its own embedded evaluator and application contract. See [Call Lispex Rules](https://topaz.ooo/v5.21/en/docs/guides/lispex-application). The standalone Lispex product version and the component included in Topaz are separate identities.

## License

Lispex is released under the [Apache License 2.0](LICENSE), for both the npm package and the native executables. See [NOTICE](NOTICE). The licenses of the libraries built into the native executables are in [THIRD-PARTY-NOTICES.txt](https://www.lispex.com/dl/v1.21.3/THIRD-PARTY-NOTICES.txt) for each release. The evaluator source is not part of this repository.
