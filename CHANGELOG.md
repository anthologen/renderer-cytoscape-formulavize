# Changelog

## [2.0.0](https://github.com/anthologen/renderer-cytoscape-formulavize/compare/v1.0.3...v2.0.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **cyPopperExtender:** last description no longer overwrites previous ones in name bindings
* **cyPopperExtender:** name binding description styleTag precedence flipped

### Features

* Add autocompletion for Cytoscape style properties ([#49](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/49)) ([c1e98d3](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/c1e98d39ddf9af3c2b0acd5b827f68a6f452226a))
* add dark mode and improve UI components ([#54](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/54)) ([196af77](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/196af77dec9398d4e393ed5a5f57671d92d1980a))
* add global style binding syntax ([#52](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/52)) ([5f30cf6](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/5f30cf6b22da5d69f309ffe6ff232f19a17f01ff))
* add RendererDirective support ([#74](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/74)) ([a42f179](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/a42f17993c4e4e84b945da5b6eb537dbd0d3ca5e))
* **cli:** add CLI for headless renders ([#73](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/73)) ([eb7fd98](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/eb7fd98274098e25d6d69e705807c67b2077aac4))
* **cyGraph:** add basic namespace visualization ([1c3a1a0](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/1c3a1a04dff349b60d87b858471356e360346924))
* **cyGraph:** add scoped Cytoscape StyleSheets ([8bf8e45](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/8bf8e45110ea1dc8c86ff73f9f5f10d93c101ba4))
* **cyGraph:** add styling to namespaces ([0a5ecf3](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/0a5ecf3b39a9c730c6f28697e53908eb5ed7fe76))
* **cyPopperExtender:** add description poppers for dag nodes ([0aaf7d9](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/0aaf7d95d914d94b39edc0d57bb898e0d834dd19))
* **cyPopperExtender:** add lineageSelectors to descriptions ([b9d7116](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/b9d71166330e5d0aaf6f3eb5eb76f9666bdfdb28))
* **cyPopperExtender:** allow name bindings to have multiple descriptions ([f00abfd](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/f00abfd475d5316412ad4b94e56cebf845019f05))
* **cyPopperExtender:** reverse styleTag precedence in name binding ([181fdb6](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/181fdb67e81d20997402f1231da2cb99a135101e))
* **cyPopperExtender:** scoped style tags on individual elements handled ([01b5d8c](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/01b5d8cf196f74716c098785d683d8a60b9ab88d))
* **cyStyleSheetsFactory:** scoped style tags apply to individual elements ([83229d0](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/83229d0716ea27791f9c9e9d68ab7f5cf796c329))
* **CytoscapeRenderer:** Add additional layout options to Cytoscape renderer ([#75](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/75)) ([9264a42](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/9264a42f9db0b1ee5826f0f6a86ac8d35d398873))
* **importer:** cli can import for local file paths ([#84](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/84)) ([c49c7e7](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/c49c7e742ba0faea18443602b970a89ae1b0c082))
* package the Cytoscape renderer plugin ([3348d6d](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/3348d6d24a6f2b17a2677c37de3bb1e04f007226))
* package the cytoscape renderer standalone ([7a4d3c7](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/7a4d3c7f3e2ade9674d4faf8066da8a59804b146))
* **rendererTypes:** renderers expose supported export formats ([c9bf121](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/c9bf121e025c729819043fd3b56a9a4dd0bd7e9b))
* StyleBinding to accept inline style properties and StringLiterals ([#43](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/43)) ([7fbfca8](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/7fbfca88d44ff7f601d25eda3ffc4824958b2e37))
* **tutorial:** unlock all puzzlets in debug mode ([#77](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/77)) ([ce8a69a](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/ce8a69a16e6fd1352e00ba1acc81e389d8e6b6e4))


### Bug Fixes

* adjust dark mode colors and add tab to autocomplete ([#63](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/63)) ([1eb1356](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/1eb1356680b5e73ca63b9853fa6f00efe37daa9e))
* **ci:** add npm publish ci and trigger initial release ([#7](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/7)) ([14d4586](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/14d458693d775f9b87cf6a06e0ded49e782acb6e))
* **cyDag:** dedupe namespace declarations from headless export ([#86](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/86)) ([fe4bdaa](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/fe4bdaacdd0cce986a7686ab46ab99f2d9517489))
* **cyDiffer:** diff detects removed styles then drops them ([bc53338](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/bc53338caaeaaf8b371cb2073645961280d8e5a3))
* **cyDiffer:** diff detects removed styles then drops them ([d9cc6b9](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/d9cc6b9d919ea08219d7ce2eddd286e48fcc7cbf))
* **cyPopperExtender:** add description poppers in subdags ([f957bcb](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/f957bcb44cd177ba37bb7e1f88cf0874eb803a9f))
* **cyStyleSheet:** StyleBinding resolves qualified style tags ([#44](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/44)) ([a34dcde](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/a34dcdebdd2436d474e5b51ecb058a2cdc5467a2))
* **CytoscapeRenderer:** ensure consistent visual order between DAG changes ([#61](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/61)) ([4ebb29d](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/4ebb29d37d0fa00604e38686e429ddf0368fcbf4))
* dag layout to loosely preserve insertion order ([#47](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/47)) ([7f062de](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/7f062de326bed5ebc358aaf4a15bdbb717bba052))
* descriptions render properly in image export ([#59](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/59)) ([7ccc3be](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/7ccc3be78251ff42542e345ced4902e6b906d4bb))
* import file-saver as a default export ([5f65844](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/5f65844f91bab83d8746480cc3f6a3580687c56e))
* make vue an optional peer dependency ([6bf5358](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/6bf53587d4aacdfafac8c1c538e76d646ab5d818))
* make vue an optional peer dependency ([a205739](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/a2057390837865691984b2c550487608119519b5))


### Performance Improvements

* Implement stable ID system for graph diffing to detect topological changes to trigger re-layout ([#57](https://github.com/anthologen/renderer-cytoscape-formulavize/issues/57)) ([c8238b5](https://github.com/anthologen/renderer-cytoscape-formulavize/commit/c8238b5fcc204015313806adfc4c09ec0bf1e637))

## [1.0.3](https://github.com/formulavize/renderer-cytoscape-formulavize/compare/v1.0.2...v1.0.3) (2026-12-31)


### Bug Fixes

* **ci:** add npm publish ci and trigger initial release ([#7](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/7)) ([14d4586](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/14d458693d775f9b87cf6a06e0ded49e782acb6e))

## [1.0.2](https://github.com/formulavize/renderer-cytoscape-formulavize/compare/v1.0.1...v1.0.2) (2026-12-23)


### Bug Fixes

* **cyDiffer:** diff detects removed styles then drops them ([bc53338](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/bc53338caaeaaf8b371cb2073645961280d8e5a3))
* **cyDiffer:** diff detects removed styles then drops them ([d9cc6b9](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/d9cc6b9d919ea08219d7ce2eddd286e48fcc7cbf))

## [1.0.1](https://github.com/formulavize/renderer-cytoscape-formulavize/compare/v1.0.0...v1.0.1) (2026-12-02)


### Bug Fixes

* make vue an optional peer dependency ([6bf5358](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/6bf53587d4aacdfafac8c1c538e76d646ab5d818))
* make vue an optional peer dependency ([a205739](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/a2057390837865691984b2c550487608119519b5))

## 1.0.0 (2026-12-01)


### ⚠ BREAKING CHANGES

* **cyPopperExtender:** last description no longer overwrites previous ones in name bindings
* **cyPopperExtender:** name binding description styleTag precedence flipped

### Features

* Add autocompletion for Cytoscape style properties ([#49](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/49)) ([c1e98d3](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/c1e98d39ddf9af3c2b0acd5b827f68a6f452226a))
* add dark mode and improve UI components ([#54](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/54)) ([196af77](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/196af77dec9398d4e393ed5a5f57671d92d1980a))
* add global style binding syntax ([#52](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/52)) ([5f30cf6](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/5f30cf6b22da5d69f309ffe6ff232f19a17f01ff))
* add RendererDirective support ([#74](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/74)) ([a42f179](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/a42f17993c4e4e84b945da5b6eb537dbd0d3ca5e))
* **cli:** add CLI for headless renders ([#73](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/73)) ([eb7fd98](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/eb7fd98274098e25d6d69e705807c67b2077aac4))
* **cyGraph:** add basic namespace visualization ([1c3a1a0](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/1c3a1a04dff349b60d87b858471356e360346924))
* **cyGraph:** add scoped Cytoscape StyleSheets ([8bf8e45](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/8bf8e45110ea1dc8c86ff73f9f5f10d93c101ba4))
* **cyGraph:** add styling to namespaces ([0a5ecf3](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/0a5ecf3b39a9c730c6f28697e53908eb5ed7fe76))
* **cyPopperExtender:** add description poppers for dag nodes ([0aaf7d9](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/0aaf7d95d914d94b39edc0d57bb898e0d834dd19))
* **cyPopperExtender:** add lineageSelectors to descriptions ([b9d7116](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/b9d71166330e5d0aaf6f3eb5eb76f9666bdfdb28))
* **cyPopperExtender:** allow name bindings to have multiple descriptions ([f00abfd](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/f00abfd475d5316412ad4b94e56cebf845019f05))
* **cyPopperExtender:** reverse styleTag precedence in name binding ([181fdb6](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/181fdb67e81d20997402f1231da2cb99a135101e))
* **cyPopperExtender:** scoped style tags on individual elements handled ([01b5d8c](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/01b5d8cf196f74716c098785d683d8a60b9ab88d))
* **cyStyleSheetsFactory:** scoped style tags apply to individual elements ([83229d0](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/83229d0716ea27791f9c9e9d68ab7f5cf796c329))
* **CytoscapeRenderer:** Add additional layout options to Cytoscape renderer ([#75](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/75)) ([9264a42](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/9264a42f9db0b1ee5826f0f6a86ac8d35d398873))
* **importer:** cli can import for local file paths ([#84](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/84)) ([c49c7e7](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/c49c7e742ba0faea18443602b970a89ae1b0c082))
* package the Cytoscape renderer plugin ([3348d6d](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/3348d6d24a6f2b17a2677c37de3bb1e04f007226))
* package the cytoscape renderer standalone ([7a4d3c7](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/7a4d3c7f3e2ade9674d4faf8066da8a59804b146))
* **rendererTypes:** renderers expose supported export formats ([c9bf121](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/c9bf121e025c729819043fd3b56a9a4dd0bd7e9b))
* StyleBinding to accept inline style properties and StringLiterals ([#43](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/43)) ([7fbfca8](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/7fbfca88d44ff7f601d25eda3ffc4824958b2e37))
* **tutorial:** unlock all puzzlets in debug mode ([#77](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/77)) ([ce8a69a](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/ce8a69a16e6fd1352e00ba1acc81e389d8e6b6e4))


### Bug Fixes

* adjust dark mode colors and add tab to autocomplete ([#63](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/63)) ([1eb1356](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/1eb1356680b5e73ca63b9853fa6f00efe37daa9e))
* **cyDag:** dedupe namespace declarations from headless export ([#86](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/86)) ([fe4bdaa](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/fe4bdaacdd0cce986a7686ab46ab99f2d9517489))
* **cyPopperExtender:** add description poppers in subdags ([f957bcb](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/f957bcb44cd177ba37bb7e1f88cf0874eb803a9f))
* **cyStyleSheet:** StyleBinding resolves qualified style tags ([#44](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/44)) ([a34dcde](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/a34dcdebdd2436d474e5b51ecb058a2cdc5467a2))
* **CytoscapeRenderer:** ensure consistent visual order between DAG changes ([#61](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/61)) ([4ebb29d](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/4ebb29d37d0fa00604e38686e429ddf0368fcbf4))
* dag layout to loosely preserve insertion order ([#47](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/47)) ([7f062de](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/7f062de326bed5ebc358aaf4a15bdbb717bba052))
* descriptions render properly in image export ([#59](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/59)) ([7ccc3be](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/7ccc3be78251ff42542e345ced4902e6b906d4bb))
* import file-saver as a default export ([5f65844](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/5f65844f91bab83d8746480cc3f6a3580687c56e))


### Performance Improvements

* Implement stable ID system for graph diffing to detect topological changes to trigger re-layout ([#57](https://github.com/formulavize/renderer-cytoscape-formulavize/issues/57)) ([c8238b5](https://github.com/formulavize/renderer-cytoscape-formulavize/commit/c8238b5fcc204015313806adfc4c09ec0bf1e637))
