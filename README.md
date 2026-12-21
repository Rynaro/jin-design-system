# Jin Design System

[Open the Jin Design System](https://rynaro.github.io/jin-design-system/)

Explore interactive examples and preview appearance, text-size, contrast, and motion preferences.

This repository publishes a static snapshot of the guide. The working source lives in the [Jin repository](https://github.com/Rynaro/jin/tree/main/jin-gui/src/design-system). The accompanying [design-system handbook](https://github.com/Rynaro/jin/tree/main/docs/design-system) explains its foundations, components, product patterns, research, and governance.

The guide snapshot documents 24 components, 65 tokens, and 32 research references. `SOURCE_COMMIT` records the Jin source revision used to prepare this release. Create a new export when the source changes.

## Reproduce a snapshot

From a checkout of the Jin repository

```sh
npm --prefix jin-gui ci
npm --prefix jin-gui run build
npm --prefix jin-gui run export:design-system
```

The generated guide is `.artifacts/design-system/design-system.html`. It is the release artifact published as `index.html`.

## License

Jin is distributed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE). Third-party notices for the bundled Inter font are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
