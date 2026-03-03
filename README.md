# FashionGAN: Deep Convolutional Generative Adversarial Network

This project implements a Deep Convolutional Generative Adversarial Network (DCGAN) using PyTorch to generate synthetic fashion items based on the FashionMNIST dataset.

## Architecture
The model consists of two main components:
* **Generator**: A series of `ConvTranspose2d` layers that transform a 128-dimensional latent vector into a grayscale image.
* **Discriminator**: A convolutional neural network using `LeakyReLU` and `Dropout` to distinguish between real and generated images.

## Training Details
| Parameter | Value |
| :--- | :--- |
| Latent Dimension | 128 |
| Batch Size | 128 |
| Learning Rate | 0.0002 |
| Optimizer | Adam (Betas: 0.5, 0.999) |
| Epochs | 200 |
| Device | CUDA (if available) |
| Loss Function | Binary Cross Entropy (BCELoss) |

## Results
The model was trained for 200 epochs. Below are the loss metrics recorded during the final stages of training:

| Epoch | Discriminator Loss | Generator Loss |
| :--- | :--- | :--- |
| 1 | 0.6902 | 1.9818 |
| 50 | 1.2093 | 1.0160 |
| 100 | 1.1834 | 0.9548 |
| 150 | 1.3563 | 0.9680 |
| 200 | 1.3481 | 0.9180 |

<img width="599" height="627" alt="image" src="https://github.com/user-attachments/assets/a2d01954-247f-4799-a491-de3ad7467c8b" />
