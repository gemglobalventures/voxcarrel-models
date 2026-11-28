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
