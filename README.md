# Lispex

Lispex is a language for writing business rules, such as a publisher's typesetting rules. Rule evaluation has no ambient access to files or the network. For deterministic evaluation, keep the rule, input, evaluator and resource limits fixed. Use the native embedding route with explicit limits for untrusted rules.

[Website](https://www.lispex.com) · [Playground](https://www.lispex.com/v1.21/en/play) · [Roadmap](https://www.lispex.com/v2.0/en/docs/project/roadmap) · [Download 1.21.3](https://www.lispex.com/v1.21/en/downloads) · [Topaz](https://github.com/studiohaze/topaz)

## Two lines of Lispex

| Version | Status | What it is |
| --- | --- | --- |
| 1.21.3 | **Stable** | The release you can install and use today. Its releases are published here. |
| 2.0 | **Spec-first redesign** | A specification written first and an evaluator that follows it. The plan is to ship it on its own and also provide the rule module for Topaz 6. |

## Where 2.0 is going

Lispex 2 starts from the specification. The evaluator is being developed against the specification. The [roadmap](https://www.lispex.com/v2.0/en/docs/project/roadmap) describes the verification goals and known limitations. Recorded results apply to the version and conditions tested.

Lispex 2 is planned as a standalone release once its specification checks pass, with an npm package, native executable and browser playground.

The Topaz 6 plan includes Lispex 2 as its rule module. A Topaz program would supply the input and limits. ATLAS is a planned product validation case for the Topaz 6 release; the standalone Lispex 2 release has its own criteria. See the [Topaz roadmap](https://topaz.ooo/en/roadmap) for the integration plan.

The Lispex 2 publication plan includes the language specification, embedding contract and conformance suite. These materials let developers examine the supported rules and verification scope.

## Use Lispex 1.21.3 today

```sh
npm install -g lispex@1.21.3          # Node.js 18 or later
curl -fsSL https://www.lispex.com/install.sh | sh    # native, macOS and Linux
```

On Windows, run `irm https://www.lispex.com/install.ps1 | iex` in PowerShell. Native executables for every platform and their SHA-256 checksums are on the [download page](https://www.lispex.com/v1.21/en/downloads).

Start with [First Program](https://www.lispex.com/v1.21/en/docs/getting-started). The native executable includes a language server (`lispex lsp`), and the [CLI reference](https://www.lispex.com/v1.21/en/docs/reference/cli#connect-an-editor) shows how to connect an editor. Syntax highlighting is available for [VS Code](https://github.com/studiohaze/vscode-lispex), [Tree-sitter](https://github.com/studiohaze/tree-sitter-lispex), [highlight.js](https://github.com/studiohaze/highlightjs-lispex), [Prism](https://github.com/studiohaze/prism-studiohaze), [Pygments](https://github.com/studiohaze/pygments-topaz-lispex) and [Rouge](https://github.com/studiohaze/rouge-studiohaze).

## Choose an evaluation route

Use the Interpreter and full-profile VM for trusted rule source. They do not meter all guest-controlled work or logical allocation. For untrusted rules, use the native `lispex embed` route with the import-free WASM evaluator, its specified language profile and preparation and evaluation limits. A host deadline or process termination is an operational failure, not a deterministic rule result. Choose the appropriate route and enforce application-level resource limits; see [Choosing a runtime](https://www.lispex.com/v1.21/en/docs/guides/choosing-runtime) and [Bounded embedding](https://www.lispex.com/v1.21/en/docs/guides/bounded-embedding).

Topaz 5.21 has its own embedded evaluator and application contract. See [Call Lispex Rules](https://topaz.ooo/v5.21/en/docs/guides/lispex-application). The standalone Lispex product version and the component included in Topaz are separate identities.

## License

Lispex is released under the [Apache License 2.0](LICENSE), for both the npm package and the native executables. See [NOTICE](NOTICE). Each release also includes `THIRD-PARTY-NOTICES.txt` with the licenses of the libraries built into the executables. The evaluator source is not part of this repository.
