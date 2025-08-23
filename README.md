# Landscape Image Colorization Autoencoder

![Black and white to colour](sample_result.png)


This project implements a **PyTorch-based convolutional autoencoder** for automatic colorization of grayscale landscape images. The model is trained to reconstruct colored images from their grayscale counterparts, learning a data-driven mapping for realistic colorization.

## Features

- Custom `LandscapeDataset` class for easy loading of paired grayscale and color images
- Data pipeline using PyTorch `DataLoader` and torchvision transforms
- Deep convolutional autoencoder model (encoder+decoder)
- Hardware acceleration: CUDA support if available
- Visualization routines for both training data and model predictions
- Progress monitoring with tqdm

## Folder Structure
/colouring-images/

color/      # Folder with original color images 

gray/       # Folder with corresponding grayscale images

**Each image in `gray/` must have the same filename as its colored version in `color/`.**

## Setup and Installation

1. Clone this repository and prepare the dataset as shown above.
2. Install required Python libraries:
    ```
    pip install torch torchvision matplotlib pillow tqdm
    ```
3. Edit the dataset path in the `LandscapeDataset` class if needed.

## Usage

- Simply run the script to load data, train the model, and visualize results.
- Configuration (hyperparameters, epochs, etc.) is adjustable at the top of the script.



## Model Architecture

- **Encoder:** 4 convolutional layers (increasing channels, downsampling)
- **Decoder:** 4 transposed convolutional layers (upsampling, reconstructs color)
- **Activations:** ReLU, final Sigmoid

## Hyperparameters

| Parameter       | Value        |
| ---             | ---          |
| Batch size      | 32           |
| Image size      | 150 x 150 px |
| Epochs          | 10           |
| Optimizer       | Adam         |
| Loss function   | MSE Loss     |
| Device          | CUDA/CPU     |

## Customization

- Adjust transforms, model architecture, loss, or optimizer for experimentation.
- Use a larger/different image dataset for broader applications.

## Contact

Project by Aditi Sahu.  
For questions, email: aditisahu24@iitk.ac.in
