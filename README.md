# Image Classification using Convolutional Neural Networks (CNN)

## Objective

The objective of this project is to develop a **Convolutional Neural Network (CNN)** capable of automatically classifying images as either **Cat** or **Dog**. This project demonstrates the complete deep learning workflow, including data preprocessing, model development, training, and evaluation using TensorFlow/Keras. The model learns image features through convolution and pooling operations to accurately distinguish between the two classes.

---

## Dataset

**Dataset Name:** Dog and Cat Classification Dataset

**Source:** Kaggle

**Dataset Link:**  
https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset

### Dataset Description

The dataset consists of images belonging to two categories:

- Cat
- Dog

The images have different sizes, backgrounds, lighting conditions, and orientations, making the classification task more realistic. During preprocessing, all images are resized to **128 × 128 pixels** before training.

---

## Libraries Used

The following Python libraries were used:

- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- OS

---

## Methodology

The project was implemented using the following steps:

1. Downloaded the dataset directly from Kaggle using the Kaggle API.
2. Loaded the dataset and explored its folder structure.
3. Displayed sample images along with their class labels.
4. Resized all images to **128 × 128 pixels**.
5. Normalized pixel values to the range **0–1**.
6. Split the dataset into:
   - **80% Training Data**
   - **20% Testing (Validation) Data**
7. Created image data generators using `ImageDataGenerator`.
8. Built a Convolutional Neural Network (CNN).
9. Compiled the model using the Adam optimizer and Binary Crossentropy loss function.
10. Trained the model for **10 epochs**.
11. Evaluated the trained model using various performance metrics.
12. Visualized the learning process using accuracy and loss graphs.

---

## CNN Architecture

The CNN model consists of the following layers:

| Layer | Configuration |
|-------|---------------|
| Conv2D | 32 Filters, 3×3 Kernel, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 64 Filters, 3×3 Kernel, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 128 Filters, 3×3 Kernel, ReLU |
| MaxPooling2D | 2×2 |
| Flatten | Converts feature maps into a one-dimensional vector |
| Dense | 128 Neurons, ReLU Activation |
| Output Layer | 1 Neuron, Sigmoid Activation |

### Model Configuration

- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Evaluation Metric:** Accuracy
- **Epochs:** 10
- **Batch Size:** 32
- **Image Size:** 128 × 128

---

## Results

The trained CNN achieved the following performance:

| Metric | Value |
|---------|-------:|
| Test Accuracy | **81.49%** |
| Precision | **78.33%** |
| Recall | **87.07%** |
| F1-Score | **82.47%** |

### Evaluation Metrics

The model was evaluated using:

- Test Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

---

## Observations

- The CNN achieved a **test accuracy of 81.49%**, indicating good performance in classifying cat and dog images.
- The **precision of 78.33%** shows that most positive predictions made by the model are correct.
- The **recall of 87.07%** indicates that the model successfully identifies the majority of images belonging to the positive class.
- The **F1-score of 82.47%** demonstrates a good balance between precision and recall.
- The accuracy increased steadily while the loss decreased during training, indicating that the model learned meaningful image features.

---

## Conclusion

This project successfully implemented a **Convolutional Neural Network (CNN)** to classify images of cats and dogs. After preprocessing the dataset by resizing images to **128 × 128 pixels** and normalizing pixel values, the CNN was trained for **10 epochs** using the Adam optimizer and Binary Crossentropy loss function. The final model achieved a **test accuracy of 81.49%**, along with a **precision of 78.33%**, **recall of 87.07%**, and an **F1-score of 82.47%**, demonstrating good classification performance.

The convolution layers automatically extracted important visual features such as edges, textures, and shapes, while the pooling layers reduced the spatial dimensions and computational complexity of the model. Compared to traditional Artificial Neural Networks (ANNs), CNNs preserve spatial information and automatically learn hierarchical image features, making them significantly more effective for image classification tasks. However, CNNs require larger labeled datasets and greater computational resources, which can increase training time.

---

## Repository Structure

```text
Assignment-9/
│── Assignment-9.ipynb
│── README.md
└── images/
    ├── accuracy_graph.png
    ├── loss_graph.png
    └── confusion_matrix.png
```

---

## Future Improvements

- Apply data augmentation to improve model generalization.
- Train the model for more epochs with Early Stopping.
- Use Transfer Learning models such as VGG16, ResNet50, or MobileNet to improve accuracy.
- Perform hyperparameter tuning to optimize model performance.
- Deploy the trained model as a web application using Streamlit or Flask.

---

## Author

**Omal Hari**

B.Tech Computer Science and Engineering (Health Informatics)

VIT Bhopal University
