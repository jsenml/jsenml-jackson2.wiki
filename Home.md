# JSenML Jackson 2

Legacy Jackson 2 (`com.fasterxml.jackson`) backends of the SenML JSON and CBOR representations: codecs registered as the
provider `jackson2`, and Jackson modules that read and write `SenmlPack` and `SenmlRecord` with any Jackson 2 mapper.

> These pages live in the [`docs/`][docs-folder] folder of the repository and are published to the wiki on every push
> to `main`. Edit them there - changes made directly in the wiki are overwritten on the next publish.

## Contents

*   [Codecs and Modules](./Codecs-and-Modules) - codecs, backend selection, own mappers and Jackson modules.
*   [Development](./Development) - building, conventions, CI, releasing, architecture decisions and these docs.

## At a glance

*   **Java:** 8+ (multi-release JAR), JPMS modules on 9+, JSpecify nullness annotations
*   **Dependencies:** Jackson 2, `jsenml-facade`
*   **License:** Apache 2.0

[docs-folder]: https://github.com/jsenml/jsenml-jackson2/tree/main/docs
