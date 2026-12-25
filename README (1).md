# Nous 2

The Nous language with the power to build big AI models from zero: no other model at all, its own vocabulary learned
from your data, and weights that start random. From a tiny model in a few minutes up to a model the size of the big
ones, as far as your cards allow. If you want, it can also train ready-made open models.

A program is Nous 2 when its first line says `nous 2`. The rest of Nous works as before.

## Getting started

**Windows:** double-click `nous.bat`. The first time it finds your graphics card and installs the right PyTorch.
Then:

    nous examples\14-nous2-from-zero.nous

**Mac and Linux:**

    ./nous.sh examples/18-nous2-install.nous
    ./nous.sh examples/14-nous2-from-zero.nous

Cards: NVIDIA, AMD (ROCm on Linux, DirectML on Windows), Intel, Apple. Without a card it runs on the CPU, more slowly.

## Examples

- `14` a model from zero, from your own texts
- `15` your own chatbot from zero, with questions and answers
- `16` training a ready-made open model (optional)
- `17` a big model: `plan` tells you the memory, data and time
- `18` installation

## Good to know

- Models are saved in the `models` folder. If training stops, run it again and it continues where it left off.
- It uses all the cards in one machine by itself.
- `export` puts the model in Ollama, so you can talk to it from Kombos or other programs. Ollama must be running.
- Training on several machines together: with Kombos and Kombos Server ("Run on all" in the Studio).
- `make_data` asks another AI to write examples. It's optional: for a pure from-zero model, give it your own texts.

The full guide is in `NOUS.md`, with Nous 2 in the section "Nous 2".
