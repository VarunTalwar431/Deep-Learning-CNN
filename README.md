# Deep Learning for Image Classification — CNN & Vision Transformer

**University of Alberta 

## Overview

This project explores deep learning for image classification on the CIFAR-10 dataset. It compares convolution-based and attention-based neural networks, as well as different transfer learning strategies.

The project includes a Convolutional Neural Network (CNN) baseline, a Vision Transformer (ViT) trained from scratch, and experiments with an ImageNet-pretrained ViT using linear probing, Low-Rank Adaptation (LoRA), and full fine-tuning.

## Project Highlights

- Implemented a CNN and a Vision Transformer for multi-class image classification.
- Compared training from scratch with transfer learning from pretrained transformer weights.
- Explored parameter-efficient fine-tuning using LoRA alongside linear probing and full fine-tuning.
- Used a reproducible dataset split and training-only data augmentation for consistent model comparisons.
- Separated validation from final test evaluation to prevent test-set leakage during model development.

## Dataset

CIFAR-10 consists of 60,000 colour images (32 × 32 pixels) across 10 object classes.

| Split | Images |
| --- | ---: |
| Training | 45,000 |
| Validation | 5,000 |
| Test | 10,000 |

The training and validation sets were generated with a fixed random seed of **328**, with indices stored in `cifar10_split_seed328.npz` and reused across experiments.

Training augmentation included random cropping with padding and random horizontal flipping. Validation and test preprocessing was deterministic, and the official test set was reserved for final evaluation.

## Models and Experimental Approach

| Model | Approach |
| --- | --- |
| CNN | Convolutional baseline trained from scratch |
| Vision Transformer (ViT) | Attention-based image classifier trained from scratch |
| ViT — Linear Probing | Pretrained backbone frozen; classifier trained on CIFAR-10 |
| ViT — LoRA | Low-rank adaptation of pretrained weights for parameter-efficient fine-tuning |
| ViT — Full Fine-Tuning | Pretrained model adapted by updating its parameters |

The pretrained experiments used `google/vit-base-patch16-224-in21k`.

### Training Configuration

| Experiment | Configured epochs | Batch size |
| --- | ---: | ---: |
| CNN | 30 | 128 |
| ViT from scratch | 30 | 128 |
| Linear probing | 2 | 64 |
| LoRA | 3 | 64 |
| Full fine-tuning | 3 | 64 |

The scratch ViT used a learning rate of 0.0003, and the LoRA configuration used rank 8.

## Evaluation

The experiments were designed to compare classification performance across the five model configurations using the same training, validation, and test splits.

The comparison focuses on the trade-offs between learning visual features from scratch, leveraging pretrained representations, and adapting pretrained models efficiently.

## Technologies

- Python
- PyTorch
- Convolutional Neural Networks (CNNs)
- Vision Transformers (ViTs)
- Transfer learning and Low-Rank Adaptation (LoRA)
- CIFAR-10

## Running the Project

1. Open the CNN implementation and ViT experiments in the repository.
2. Set up a Python environment with the dependencies imported by the project.
3. Run the CNN experiment and generate the reproducible CIFAR-10 split.
4. Reuse the saved split when running the Vision Transformer and transfer learning experiments.
5. Evaluate the models on the validation set during development and the official test set for final reporting.

## Key Learnings

This project strengthened my understanding of convolutional feature extraction, transformer-based image classification, supervised learning, data augmentation, transfer learning, and parameter-efficient fine-tuning. It also reinforced the importance of experimental reproducibility and fair model evaluation.

## Author

**Varun Talwar**  
University of Alberta

