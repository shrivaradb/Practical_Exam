# Algorithms for All Codes – Image Enhancement Lab

All **6 experiments (Lab 1 to Lab 6)** are organized into practical folders below, each with its renamed notebook, local `vk.jpg` copy, and individual `README.md`.

## Experiment 1: Image Enhancement Techniques
- **Folder:** [`01_image_enhancement_techniques/`](01_image_enhancement_techniques/README.md)
- **Notebook:** [`01_image_enhancement_techniques.ipynb`](01_image_enhancement_techniques/01_image_enhancement_techniques.ipynb)

**Aim:** Perform brightness adjustment, contrast stretching, gamma correction, noise removal and sharpening.

**Algorithm:**

1. Import OpenCV, NumPy and Matplotlib libraries.
2. Read the input image.
3. Convert the image from BGR to RGB format.
4. Increase and decrease brightness by adding and subtracting pixel values.
5. Perform contrast stretching using different scaling factors.
6. Apply gamma correction to adjust image brightness.
7. Remove noise using Gaussian Blur and Median Blur.
8. Sharpen the image using a sharpening kernel.
9. Display all the enhanced images.
10. Compare the results with the original image.

## Experiment 2: Histogram Equalization and Mean Filter
- **Folder:** [`02_histogram_equalization_and_mean_filter/`](02_histogram_equalization_and_mean_filter/README.md)
- **Notebook:** [`02_histogram_equalization_and_mean_filter.ipynb`](02_histogram_equalization_and_mean_filter/02_histogram_equalization_and_mean_filter.ipynb)

**Aim:** Improve image contrast using histogram equalization and remove noise using a mean filter.

**Algorithm:**

1. Import OpenCV and Matplotlib libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Apply histogram equalization to improve image contrast.
5. Display the original and equalized images.
6. Plot the histograms of both images for comparison.
7. Apply a mean filter to the grayscale image.
8. Display the original and mean-filtered images.
9. Compare the results.

## Experiment 3: Discrete Cosine Transform (DCT)
- **Folder:** [`03_discrete_cosine_transform_dct/`](03_discrete_cosine_transform_dct/README.md)
- **Notebook:** [`03_discrete_cosine_transform_dct.ipynb`](03_discrete_cosine_transform_dct/03_discrete_cosine_transform_dct.ipynb)

**Aim:** Apply DCT and quantization to simulate JPEG image compression.

**Algorithm:**

1. Import the required libraries.
2. Read the input image and convert it into grayscale.
3. Extract an 8×8 block from the image.
4. Subtract 128 from each pixel for level shifting.
5. Apply 2D Discrete Cosine Transform (DCT).
6. Define the JPEG quantization table.
7. Divide DCT coefficients by the quantization table and round them.
8. Dequantize the coefficients by multiplying them with the quantization table.
9. Apply Inverse DCT (IDCT) to reconstruct the image block.
10. Add 128 to restore the original pixel range.
11. Display the original, DCT, quantized and reconstructed blocks.
12. Count the non-zero coefficients and calculate the percentage of saved coefficients.

## Experiment 4: Edge Detection and Image Sharpening
- **Folder:** [`04_edge_detection_and_image_sharpening/`](04_edge_detection_and_image_sharpening/README.md)
- **Notebook:** [`04_edge_detection_and_image_sharpening.ipynb`](04_edge_detection_and_image_sharpening/04_edge_detection_and_image_sharpening.ipynb)

**Aim:** Perform edge detection and image sharpening using different techniques.

**Algorithm:**

1. Import OpenCV, NumPy and Matplotlib libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Apply Sobel edge detection in horizontal and vertical directions.
5. Combine both gradients to obtain Sobel edges.
6. Apply Canny edge detection using threshold values 50 and 150.
7. Apply Laplacian edge detection.
8. Define a sharpening kernel and apply it to the image.
9. Apply Gaussian Blur to the image.
10. Perform unsharp masking by combining the original and blurred images.
11. Display all the edge-detected and sharpened images.
12. Compare the results.

## Experiment 5: RGB to CMY and CMYK Conversion
- **Folder:** [`05_rgb_to_cmy_and_cmyk_conversion/`](05_rgb_to_cmy_and_cmyk_conversion/README.md)
- **Notebook:** [`05_rgb_to_cmy_and_cmyk_conversion.ipynb`](05_rgb_to_cmy_and_cmyk_conversion/05_rgb_to_cmy_and_cmyk_conversion.ipynb)

**Aim:** Convert an RGB image into CMY and CMYK colour spaces.

**Algorithm:**

1. Import the required libraries.
2. Read the input RGB image.
3. Normalize pixel values between 0 and 1.
4. Convert RGB into CMY using the formula:
   - C = 1 − R
   - M = 1 − G
   - Y = 1 − B
5. Calculate the black component (K) using the minimum value of C, M and Y.
6. Calculate the new C, M and Y values for CMYK conversion.
7. Create options to select CMY or CMYK.
8. Display the individual colour channels.
9. Allow the user to upload another image.
10. Display and compare the converted colour channels.

## Experiment 6: Wavelet Decomposition of an Image
- **Folder:** [`06_wavelet_decomposition_of_an_image/`](06_wavelet_decomposition_of_an_image/README.md)
- **Notebook:** [`06_wavelet_decomposition_of_an_image.ipynb`](06_wavelet_decomposition_of_an_image/06_wavelet_decomposition_of_an_image.ipynb)

**Aim:** Perform 2D Discrete Wavelet Transform (DWT) and reconstruct the image using selected subbands.

**Algorithm:**

1. Import the required libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Resize the image to 256 × 256 pixels.
5. Normalize pixel values between 0 and 1.
6. Select the wavelet type and decomposition level.
7. Apply 2D Discrete Wavelet Transform (DWT).
8. Extract four subbands:
   - Approximation (A)
   - Horizontal (H)
   - Vertical (V)
   - Diagonal (D)
9. Display all four subbands.
10. Select the subbands required for reconstruction.
11. Replace unselected subbands with zeros.
12. Apply Inverse DWT to reconstruct the image.
13. Display and compare the original and reconstructed images.

---

## Quick Revision – All 6 Experiments

| Experiment | Folder | Main Technique |
| ---------- | ------ | -------------- |
| Lab 1 | [`01_image_enhancement_techniques`](01_image_enhancement_techniques/01_image_enhancement_techniques.ipynb) | Brightness, Contrast, Gamma, Blurring, Sharpening |
| Lab 2 | [`02_histogram_equalization_and_mean_filter`](02_histogram_equalization_and_mean_filter/02_histogram_equalization_and_mean_filter.ipynb) | Histogram Equalization, Mean Filter |
| Lab 3 | [`03_discrete_cosine_transform_dct`](03_discrete_cosine_transform_dct/03_discrete_cosine_transform_dct.ipynb) | DCT, Quantization, IDCT |
| Lab 4 | [`04_edge_detection_and_image_sharpening`](04_edge_detection_and_image_sharpening/04_edge_detection_and_image_sharpening.ipynb) | Sobel, Canny, Laplacian, Sharpening |
| Lab 5 | [`05_rgb_to_cmy_and_cmyk_conversion`](05_rgb_to_cmy_and_cmyk_conversion/05_rgb_to_cmy_and_cmyk_conversion.ipynb) | RGB to CMY and CMYK |
| Lab 6 | [`06_wavelet_decomposition_of_an_image`](06_wavelet_decomposition_of_an_image/06_wavelet_decomposition_of_an_image.ipynb) | DWT, Wavelet Decomposition, IDWT |

These algorithms follow the actual code and sequence in your notebooks.
