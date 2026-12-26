# Conditional GAN on MNIST

Class-conditioned handwritten digit generation using a PyTorch conditional GAN.

**Author:** Shideh Maleki · Graduate Deep Learning coursework

## What I worked on

- Combined random noise with one-hot digit labels for the generator.
- Conditioned the discriminator on image-label pairs.
- Trained the generator/discriminator and visualized samples over training.

## Getting started

Create a Python environment, install the dependencies with `pip install -r requirements.txt`, and open `conditional_gan.ipynb` in Jupyter or Colab. Run cells in order. A GPU is recommended for training. MNIST downloads via torchvision.

## Notes

Completed a provided educational conditional-GAN exercise; existing scaffold and architecture are not presented as original research. The training notebook originally assumed CUDA. Selected sample output was generated during the original training run; it is illustrative rather than a quantitative comparison.

## Example output

![Generated MNIST samples](results/generated_digits.png)

This repository documents coursework and hands-on experiments, not a peer-reviewed result or a claim of a novel method.
