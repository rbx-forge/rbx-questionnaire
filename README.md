# rbx-questionnaire

This repository only holds the releases of **rbx-questionnaire**, so that Rokit and mise can install it by name. The source code, the issues and the documentation live in [rbx-forge/kaji](https://github.com/rbx-forge/kaji/tree/main/tools/rbx-questionnaire).

Documentation: <https://rbx-forge.github.io/kaji/rbx-questionnaire/>

## Install

With [Rokit](https://github.com/rojo-rbx/rokit):

```sh
rokit add rbx-forge/rbx-questionnaire
```

With [mise](https://mise.jdx.dev):

```sh
mise use --pin github:rbx-forge/rbx-questionnaire
```

## Where the releases come from

Each release here is a copy of the release `rbx-questionnaire-vX.Y.Z` of rbx-forge/kaji, with the same archives, made by kaji's release workflow. Check an archive with:

```sh
gh attestation verify rbx-questionnaire-v0.0.0-x86_64-pc-windows-msvc.zip --repo rbx-forge/kaji
```

Releases before 0.5.3 were built in this repository: verify those with `--repo rbx-forge/rbx-questionnaire`.

Report bugs and ask questions in [kaji's issues](https://github.com/rbx-forge/kaji/issues), with `rbx-questionnaire:` at the start of the title.
