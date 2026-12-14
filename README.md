# SymJNotebook.jl

[SymJ](https://github.com/SymJ-jl/SymJ.jl) in your browser: a notebook whose Julia runs
in the page, compiled to WebAssembly with [Whisk.jl](https://github.com/SimonDanisch/Whisk.jl)
and [BonitoBook](https://github.com/SimonDanisch/BonitoBook.jl).

**https://symj-jl.github.io/SymJNotebook.jl/** (experimental)

The first cell loads SymJ, [SymJIntegrate](https://github.com/SymJ-jl/SymJIntegrate.jl)
(integration, with [RischIntegrate](https://github.com/SymJ-jl/RischIntegrate.jl) and
[SymJOSR](https://github.com/SymJ-jl/SymJOSR.jl)), Trazo for plotting, and Latexify
(results shown as mathematics); the cells after it are yours. Nothing is installed and no
server runs Julia: the first visit downloads a few hundred MB, and Julia starts in a few
seconds.

Browsers: Chrome or Edge 137 or newer. Firefox and Safari cannot run it yet (it needs
64-bit WebAssembly memory and JavaScript Promise Integration).

## How it is published

The page is built with Whisk outside this repository and attached to the release
`site` as `site.tar.gz` (one asset, replaced by each new build). The workflow
[pages.yml](.github/workflows/pages.yml), run by hand, deploys that asset to GitHub
Pages. Each deployment replaces the site as a whole, and the copy the workflow makes is
kept for a day only, so an earlier build is not available once a new one is published.

## Licenses

The page contains SymJ and the other packages named above, each under its own license, and
the integration rules of [OpenSymbolicRules/Integration](https://github.com/OpenSymbolicRules/Integration)
(MIT License, Copyright (c) 2026 Sébastien Celles), from RUBI. This repository's own
files are under the MIT License.
