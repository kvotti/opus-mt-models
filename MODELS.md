# Models

## Firefox Translations (current)

The models are the work of Mozilla and the Firefox Translations contributors
(https://github.com/mozilla/translations).

| Files                         | Original model                            | License                                        |
|-------------------------------|-------------------------------------------|------------------------------------------------|
| `mozilla-en-ru-base.*`        | en-ru `student_base_AYqN3ysXRp2EGkEqeaA5Rg` | [MPL-2.0](https://www.mozilla.org/MPL/2.0/) |
| `mozilla-ru-en-base-memory.*` | ru-en `next26_RSpwfHrcSUC_rKTnhOEXzw`       | [MPL-2.0](https://www.mozilla.org/MPL/2.0/) |

Changes: none. The files were unpacked and renamed to `model.bin` and `vocab.spm`.

## OPUS-MT (app versions 0.1.x)

The models are the work of the Language Technology Research Group at the
University of Helsinki (OPUS-MT, https://github.com/Helsinki-NLP/Opus-MT).

| Files             | Original model                                          | License                                                      |
|-------------------|---------------------------------------------------------|--------------------------------------------------------------|
| `opus-mt-en-ru.*` | https://huggingface.co/Helsinki-NLP/opus-mt-en-ru       | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)    |
| `opus-mt-ru-en.*` | https://huggingface.co/Helsinki-NLP/opus-mt-ru-en       | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)    |

Changes: the weights were converted to the CTranslate2 format and quantized to
int8. The SentencePiece tokenizers are unmodified.

This project is not affiliated with or endorsed by Mozilla or the University of Helsinki.
