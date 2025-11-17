# Task 1: Edge AI Prototype – Recyclable Item Classifier

## Objective
Train a lightweight image classification model to recognize recyclable items and deploy it on edge devices using TensorFlow Lite.

## Tools
- Python 3.10+
- TensorFlow 2.x
- Keras
- NumPy, Matplotlib, Seaborn
- Jupyter Notebook
- Dataset: [TrashNet](https://github.com/garythung/trashnet)

## Notebook


## Steps (Inside Notebook)
1. **Load Dataset:** Load and preprocess images from subfolders per class.  
2. **Create Model:** MobileNetV2-based lightweight model optimized for edge deployment.  
3. **Train Model:** Train with training dataset and validate performance.  
4. **Evaluate Model:** Generate classification report and confusion matrix.  
5. **Convert to TensorFlow Lite:** Optimize model for edge devices.  
6. **Test TFLite Model:** Run inference on sample images.

## Outputs
- Model accuracy and validation metrics  
- Confusion matrix visualization  
- Optimized TFLite model (`recyclable_classifier.tflite`)  
- Sample predictions on images

## Setup Instructions
1. Open the notebook in Jupyter.  
2. Install required packages:

```bash
pip install tensorflow numpy matplotlib seaborn

Task1_EdgeAI_RecyclableClassifier/dataset-resized/
