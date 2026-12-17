# Models

The translation models are the work of the Language Technology Research Group
at the University of Helsinki (OPUS-MT, https://github.com/Helsinki-NLP/Opus-MT).

| Files             | Original model                                          | License                                                      |
|-------------------|---------------------------------------------------------|--------------------------------------------------------------|
| `opus-mt-en-ru.*` | https://huggingface.co/Helsinki-NLP/opus-mt-en-ru       | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)    |
| `opus-mt-ru-en.*` | https://huggingface.co/Helsinki-NLP/opus-mt-ru-en       | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)    |

Changes: the weights were converted to the CTranslate2 format and quantized to
int8. The SentencePiece tokenizers are unmodified.

This project is not affiliated with or endorsed by the University of Helsinki.
