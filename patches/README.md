# Changes to the translation engines

The app includes modified versions of two libraries. These patches contain all
changes to their source code. Each patch is available under the license of the
file it changes.

## Bergamot Translator (MPL-2.0)

Base: https://github.com/browsermt/bergamot-translator, commit
`9271618ebbdc5d21ac4dc4df9e72beb7ce644774`, with submodules.

| Patch                               | Apply in                                                |
|-------------------------------------|---------------------------------------------------------|
| `bergamot-free-model-file.patch`    | repository root                                         |
| `bergamot-marian.patch`             | `3rd_party/marian-dev`                                  |
| `bergamot-sentencepiece-clang.patch` | `3rd_party/marian-dev/src/3rd_party/sentencepiece`     |

The app is built with unmodified PCRE2 10.39. The generated file
`build_info.cpp` in Marian is replaced with one that returns empty strings, so
that local build paths are not embedded in the library.

## CTranslate2 (MIT)

Base: https://github.com/OpenNMT/CTranslate2, tag `v4.9.3`. Apply both
`ctranslate2-*.patch` files in the repository root.

## Applying a patch

    git apply --ignore-whitespace path/to/name.patch
