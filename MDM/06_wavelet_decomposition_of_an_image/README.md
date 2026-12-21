# Experiment 6: Wavelet Decomposition of an Image

**Aim:** Perform 2D Discrete Wavelet Transform (DWT) and reconstruct the image using selected subbands.

## Algorithm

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
