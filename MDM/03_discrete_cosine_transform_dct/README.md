# Experiment 3: Discrete Cosine Transform (DCT)

**Aim:** Apply DCT and quantization to simulate JPEG image compression.

## Algorithm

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
