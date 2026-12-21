# Experiment 4: Edge Detection and Image Sharpening

**Aim:** Perform edge detection and image sharpening using different techniques.

## Algorithm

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
