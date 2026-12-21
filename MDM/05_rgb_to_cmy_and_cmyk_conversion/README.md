# Experiment 5: RGB to CMY and CMYK Conversion

**Aim:** Convert an RGB image into CMY and CMYK colour spaces.

## Algorithm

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
