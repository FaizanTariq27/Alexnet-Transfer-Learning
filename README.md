# AlexNet Transfer Learning

Image classification with **AlexNet** in **PyTorch**, using the CIFAR-10 and MNIST datasets.

## 📌 About the Project

This project explores how different training strategies affect a convolutional neural network. A model pretrained on ImageNet is adapted to classify 10 classes, and is also compared with a model trained from random weights. It also looks at how training settings change the results on handwritten digits.

## ✨ What's Inside

- **Transfer learning:** only the final layer is trained
- **Fine-tuning:** selected deeper layers are retrained
- **From scratch:** all layers start with random weights
- **Hyperparameter comparison:** two batch size and learning rate settings
- **Visualizations:** learning curves and feature maps
- **Web image test:** predicting a downloaded digit

## 📂 Datasets

| Dataset | Description | Train / Test |
|---|---|---|
| CIFAR-10 | Colour images of 10 object classes | 50,000 / 10,000 |
| MNIST | Handwritten digits (0–9) | 60,000 / 10,000 |

Images are resized to 224×224 and normalised. MNIST images are converted to three channels.

## 📊 Results

| Experiment | Test Accuracy |
|---|---|
| CIFAR-10: transfer learning (1 epoch) | 77.08% |
| CIFAR-10: from scratch (1 epoch) | 54.69% |
| CIFAR-10: fine-tuning (1 epoch) | Not evaluated |
| MNIST: classifier only, batch 8, LR 0.001 (5 epochs) | 98.43% |
| MNIST: classifier only, batch 16, LR 0.01 (5 epochs) | 30.61% |
| MNIST: fine-tuning, batch 16, LR 0.001 (3 epochs) | 98.20% |

## 💡 Key Takeaways

- Pretrained weights clearly beat random weights after one epoch.
- Training settings matter: the run with the higher learning rate and batch size performed far worse.
- On a web image of the digit 9, the fine-tuned model predicted 9, while the LR 0.01 model predicted 2.

## 🔭 Future Improvements

- Evaluate the fine-tuned CIFAR-10 model
- Train the CIFAR-10 models for more epochs
- Change batch size and learning rate one at a time

## 🛠️ Tech Stack

Python · PyTorch · Torchvision · alexnet_pytorch · scikit-learn · Matplotlib

## 📁 Project Structure

```text
├── AlexNet_CIFAR10_MNIST.ipynb
├── AlexNet_CIFAR10_MNIST_Report.pdf
└── README.md
```

## 🚀 How to Run

1. Open `AlexNet_CIFAR10_MNIST.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → GPU**.
3. Click **Runtime → Run all**.

The datasets and pretrained weights download automatically.

## 📄 Report

See [the full report](AlexNet_CIFAR10_MNIST_Report.pdf) for details.

## 👤 Author

**Faizan Tariq**, Computer Science

## 📜 Usage

You can use this project for educational purposes.
