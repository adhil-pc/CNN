🖼️ CNN — Convolutional Neural Networks

A hands-on Deep Learning and Computer Vision repository exploring Convolutional Neural Networks (CNNs)—covering core concepts, custom model building, classic CNN architectures, transfer learning, and image segmentation.

📂 Repository Structure

Show Code
Download diagram SVG

📘 Contents Overview


📄 CNN.pdf — Theoretical Notes

• Conceptual guide covering convolution operations, kernels/filters, stride, padding, pooling layers, feature maps, and receptive fields.

1. model.ipynb — Custom CNN Model

• Building a Convolutional Neural Network from scratch using Conv2D, MaxPooling2D, Dropout, and Dense layers.
• Data preprocessing, image augmentation, model compilation, training, and evaluation on image classification tasks.

2. CNN_architectures.ipynb — Classic CNN Architectures

• Exploring milestone vision architectures (such as LeNet, AlexNet, VGG, ResNet, and Inception).
• Understanding design improvements including residual connections, deeper feature extraction, and parameter efficiency.

3. Transfer_learning.ipynb — Transfer Learning & Fine-Tuning

• Leveraging pre-trained ImageNet backbones (e.g., ResNet50 / VGG16 / MobileNet) as feature extractors.
• Freezing base layers, attaching custom classification heads, and fine-tuning top layers to prevent overfitting.

4. Segmentation.ipynb — Image Segmentation

• Moving from image-level classification to pixel-level prediction.
• Exploring encoder-decoder segmentation pipelines (such as U-Net) and mask generation.

🛠️ Tech Stack

• Language: Python 3.x
• Deep Learning Frameworks: TensorFlow / Keras
• Supporting Libraries: NumPy, Matplotlib, OpenCV / PIL
• Environment: Jupyter Notebook

🚀 Getting Started

1. Clone the repository:bash
git clone https://github.com/adhil-pc/CNN.git
cd CNN
Use code with caution.
2. Install dependencies:bash
pip install tensorflow numpy matplotlib opencv-python jupyter
Use code with caution.
3. Launch Jupyter Notebook:bash
jupyter notebook
Use code with caution.
Review CNN.pdf for theoretical foundations, then explore the notebooks in order (model.ipynb → CNN_architectures.ipynb → Transfer_learning.ipynb → Segmentation.ipynb).

🎯 Key Takeaways

• How convolutional and pooling layers extract spatial hierarchies of features from images.
• When to build a custom CNN versus leveraging pre-trained architectures via transfer learning.
• Architectural differences between image classification and dense pixel-level segmentation.
