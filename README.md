# VoxCarrel models

Model files that [VoxCarrel](https://voxcarrel.com) fetches when you ask it to. Each is a release of this repository. Nothing here is code.

## e5-small-v2, for a Mac

`e5-small-v2.zip` holds:

- `e5small.mlpackage`: the text-embedding model [intfloat/e5-small-v2](https://huggingface.co/intfloat/e5-small-v2), converted to Core ML so that it runs on a Mac with no other software. It takes up to 256 tokens and returns one vector of 384 numbers; the averaging and normalising are inside the model. Weights are stored as 16-bit floats.
- `vocab.txt`: the model's own vocabulary, unchanged.

The model is the work of its authors (Liang Wang and others, "Text Embeddings by Weakly-Supervised Contrastive Pre-training", 2022), who released it under the MIT licence. The conversion changes its format and nothing else. The licence is in `LICENSE`.

VoxCarrel checks the file's SHA-256 before keeping it:

```
1fe6fbe74bf0af06f503ca65362f60928c69eecea966992d8d2c4ea037f7427c  e5-small-v2.zip
```

The model runs entirely on your Mac. Fetching it is the only time the network is used.

## Whisper large-v3-turbo, for whisper.cpp

`ggml-large-v3-turbo.bin` is OpenAI's speech-recognition model [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo), in the format [whisper.cpp](https://github.com/ggml-org/whisper.cpp) reads. It is the file published with whisper.cpp, unchanged, kept here so that VoxCarrel always fetches the same one. It is about 1.6 GB.

The model is the work of OpenAI, who released it under the MIT licence; whisper.cpp, which defines the file's format, is the work of the ggml authors, also under the MIT licence. Both notices are in `LICENSE`.

VoxCarrel checks the file's SHA-256 before keeping it:

```
1fc70f774d38eb169993ac391eea357ef47c88757ef72ee5943879b7e8e2bc69  ggml-large-v3-turbo.bin
```

The model runs entirely on your Mac. Fetching it is the only time the network is used.
