# LinSpectacles Metapackages

**Dependency-only RPM metapackages for composing LinSpectacles installation sets.**

The four packages remain independently versioned. They express installation relationships only and contain no runtime payload. The six official Hub Modules are maintained under [`../modules/`](../modules/); the Hub and inspector applets retain independent repositories.

| Metapackage | Composition | Source version |
| --- | --- | --- |
| [`linspectacles`](linspectacles/) | Recommends Hub and module metapackage | 0.0.5 |
| [`linspectacles-applets`](linspectacles-applets/) | Recommends all 50 official applets | 0.0.3 |
| [`linspectacles-modules`](linspectacles-modules/) | Recommends all six official Hub Modules | 0.0.4 |
| [`linspectacles-full`](linspectacles-full/) | Requires core and applet metapackages | 0.0.2 |

```text
linspectacles-full
├── linspectacles (required)
│   ├── linspectacles-hub (recommended)
│   └── linspectacles-modules (recommended)
│       └── six module RPMs (recommended)
└── linspectacles-applets (required)
    └── 50 applet RPMs (recommended)
```

With standard DNF weak-dependency behaviour, recommended packages are installed by default and can be removed independently. No exact version pins are introduced. The full metapackage hard-requires only the two sibling metapackages.

Each package has a `README.md` and `packaging/rpm/` containing its RPM instructions, spec and builder. From the repository root, for example:

```bash
bash metapackages/linspectacles-modules/packaging/rpm/build-rpm-fedora.sh --prepare-only
```

Omit `--prepare-only` on Fedora with `rpm-build` installed to build RPM and SRPM. The shared [LICENSE](../LICENSE) is used by all four builders.

Repository: https://github.com/linspectacles/linspectacles
