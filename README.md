# Wine FIT

**Fidelity. Implementation. Testing.**

Wine FIT is an experimental fork of Wine dedicated to improving Windows compatibility through empirical research, native Windows reference testing, and careful implementation of missing or incomplete functionality.

Originally started as a project to address Chromium sandbox compatibility issues, Wine FIT has since expanded into a broader effort to improve the accuracy and completeness of Wine's Windows API implementations.

## Development Principles

The project prioritizes:

- Accurate Windows API behavior.
- Functional implementations over application-specific workarounds.
- Preservation of security mechanisms.
- Native Windows reference testing.
- Regression prevention and maintainable code.

Compatibility improvements are guided by observable Windows behavior rather than assumptions about its internal implementation.

## Building and Usage

Wine FIT can be built and used in the same way as upstream Wine.

For build instructions, system requirements, and general usage, please refer to the [original Wine documentation](WINE.md).

> [!WARNING]
> Wine FIT is in early development and is not recommended for production use. Experimental changes may introduce regressions or unexpected behavior.

## Relationship to Wine

Wine FIT is an independent, unofficial fork of the Wine project.

Its goal is not to replace Wine, but to explore, implement, and validate compatibility improvements that may eventually benefit the upstream project.

All credit for the original Wine project belongs to its respective contributors.
