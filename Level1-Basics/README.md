

# Level 1: Foundational Image Processing with OpenCV

Welcome to the first stage of the **30 Days of Computer Vision** challenge! This level is dedicated to mastering the fundamental building blocks of image processing using the OpenCV library in Python.

Over the next 10 days, you will learn how to load, manipulate, and analyze images at the pixel level. These core skills are essential for tackling more complex computer vision tasks in the upcoming levels.

## Projects Roadmap (Days 01-10)

This section provides a structured overview of the projects covered in Level 1. Each project directory contains a `main.py` script and a sample `input.jpg`.

| Day | Project Title & Description                                                                                | Key Concepts & Functions                                                              |
|:---:|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 01  | **Resizing & Interpolation** <br/> Changing image dimensions while preserving quality using various algorithms. | `cv2.resize`, `cv2.INTER_AREA`, `cv2.INTER_CUBIC`, `cv2.INTER_LINEAR`                 |
| 02  | **Grayscale Conversion** <br/> Converting a 3-channel color image (BGR) to a single-channel grayscale image.   | `cv2.cvtColor`, `cv2.COLOR_BGR2GRAY`                                                  |
| 03  | **Cropping & Rotation** <br/> Selecting a Region of Interest (ROI) and rotating an image around a center point. | NumPy Slicing, `cv2.getRotationMatrix2D`, `cv2.warpAffine`                          |
| 04  | **Brightness & Contrast** <br/> Adjusting image tonality using the linear formula: $g(x,y) = \alpha \cdot f(x,y) + \beta$. | Pixel-wise operations, `cv2.convertScaleAbs`                                          |
| 05  | **Blurring & Smoothing** <br/> Applying $N \times N$ kernels to reduce noise and detail (e.g., Gaussian, Median). | Image Filtering, Kernels, `cv2.GaussianBlur`, `cv2.medianBlur`, `cv2.blur`             |
| 06  | **Edge Detection** <br/> Identifying sharp changes in intensity using gradient-based methods like Canny and Sobel. | Gradients, `cv2.Canny`, `cv2.Sobel`                                                   |
| 07  | **Color Segmentation (HSV)** <br/> Isolating objects based on their color range in the Hue-Saturation-Value space. | Color Spaces, `cv2.inRange`, `cv2.bitwise_and`                                        |
| 08  | **Watermarking (Alpha Blending)** <br/> Overlaying a semi-transparent logo or text onto an image.                | Image Blending, `cv2.addWeighted`                                                     |
| 09  | **Morphological Operations** <br/> Modifying object shapes for noise removal and feature extraction using Erosion & Dilation. | `cv2.erode`, `cv2.dilate`, `cv2.morphologyEx` (Opening/Closing)                       |
| 10  | **Histogram Equalization** <br/> Enhancing contrast by redistributing pixel intensities across the $[0, 255]$ range. | Histograms, Pixel Distribution, `cv2.equalizeHist`                                    |

## General Instructions

To run the code for any project in this level:

1.  **Navigate** to the specific day's directory (e.g., `Day01_Resizing_Interpolation`).
2.  **Ensure** you have an `input.jpg` file in that directory.
3.  **Execute** the Python script from your terminal:
    ```bash
    python main.py
    ```

---
