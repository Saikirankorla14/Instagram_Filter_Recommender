# Instagram_Filter_Recommender

📌 Project Overview

The Instagram Filter Recommender analyzes the content of an image and suggests the most suitable Instagram-style filters based on color composition, brightness, and contrast. This project leverages computer vision techniques to enhance user photos automatically.

✨ Features

Upload or capture an image from your phone.

Analyze dominant colors, brightness, and contrast using OpenCV.

Recommend a list of filters (e.g., vintage, vibrant, black & white) best suited for the image content.

Option to preview the filters before applying.

Export or save the final edited image.

🛠️ Tech Stack

Python

OpenCV – for image analysis and processing

NumPy – for numerical computations

Matplotlib – for visualization (optional)

Custom dataset – created with personal photos

📂 Dataset

Since no public dataset is used, create your own by:

Capturing photos with your phone.

Organizing them into labeled folders based on lighting, color, or style.

Using these as training/testing data for filter suggestions.

🚀 Installation & Setup

Clone the repository:

git clone <repo-url>
cd instagram-filter-recommender


Install dependencies:

pip install opencv-python numpy matplotlib


Run the application:

python main.py

📖 How It Works

Image Input – User uploads or captures an image.

Color Analysis – OpenCV calculates color histograms, brightness, and saturation.

Filter Recommendation – Algorithm matches image properties with the best filters.

Preview & Apply – User can preview and apply the chosen filter.

Save & Share – Export the final image for use on Instagram or other platforms.

🎯 Learning Outcomes

Working with OpenCV for image processing.

Extracting and analyzing image features.

Average RGB Color Descriptors of Dummy Images:
<img width="646" height="658" alt="Average RGB Color Descriptors of Dummy Images" src="https://github.com/user-attachments/assets/e273ea61-7a8e-4914-8813-1e582ce6aa9d" />

Designing a recommendation logic based on image characteristics.

Building an end-to-end photo enhancement tool.
