# Retina Autism Scanner

This repository contains a machine learning project that detects signs of autism from retinal fundus images using deep learning (PyTorch) and a Streamlit web application.

## Overview

The application takes a retinal fundus image as input, processes it using a pre-trained ResNet-18 model modified to predict the height and width of the optic disc and cup. Then, substituting these dimensions, it utilizes a pre-calculated linear regression model (loaded via `slope.pkl` and `intercept.pkl`) to determine the prediction: **Autistic** or **Not autistic**.

## Features

- **Deep Learning Model**: Utilizes a PyTorch ResNet-18 model modified to predict the dimensions of the optic disc and cup from retinal images.
- **Web Interface**: A simple and clean user interface built with Streamlit allowing for easy image uploads and real-time inference.
- **Machine Learning**: Determines autism based on derived geometric properties via a linear model.

## Project Structure

- `app.py`: The main Streamlit web application.
- `autism_classify.ipynb`: Jupyter notebook for data classification and machine learning training (calculates the slope and intercept).
- `autism_image.ipynb`: Jupyter notebook for the deep learning model (vision) training.
- `requirements.txt`: List of dependencies required to run the project.
- `retina_insights.csv`: Dataset containing insights about the retinal images.
- Additional weights: Ensure that `retina_model.pth`, `slope.pkl`, and `intercept.pkl` are present in the directory to run `app.py`.

## Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd Retina-Scanner-main
```

2. Generate the missing ML weights and Model weights using the provided Jupyter Notebooks if they are not already in the repository:
   - Run `autism_classify.ipynb` to generate `slope.pkl` and `intercept.pkl`.
   - Run `autism_image.ipynb` to generate `retina_model.pth`.

3. Install the dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start the Streamlit application:
```bash
streamlit run app.py
```

2. Open the URL provided in the terminal (usually `http://localhost:8501`).
3. Upload a retinal image (in `.jpg`, `.jpeg`, or `.png` format).
4. Click "Check Autism" to get the result.

## Dependencies

- Streamlit
- Pillow
- PyTorch (torch & torchvision)
