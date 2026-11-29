## WORKSHOP 3-Canny Edge Detection
## Name : Dhanappriya S
## Reg NO :212224230056
## Aim:
To implement Canny edge detection on an input image using OpenCV and Matplotlib in Python to identify and display its edges.

## Procedure:

1. Import the required libraries (`cv2` for image processing and `matplotlib.pyplot` for plotting).
2. Read the input image (`photo.jpg`) in grayscale mode using `cv2.imread()`.
3. Apply Gaussian blur with a $5 \times 5$ kernel using `cv2.GaussianBlur()` to reduce image noise.
4. Detect edges in the blurred image using `cv2.Canny()` with lower and upper threshold values of 50 and 150.
5. Display the original grayscale image and the resulting edge-detected image side-by-side using `matplotlib`.
## Code:
```python
import cv2
import matplotlib.pyplot as plt

# Load the image in grayscale
img = cv2.imread('photo.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Gaussian blur to reduce noise
blurred = cv2.GaussianBlur(img, (5, 5), 0)

# Apply Canny edge detection
edges = cv2.Canny(blurred, 50, 150)

# Display the original and edge-detected images
plt.figure(figsize=(10, 5))

plt.subplot(121)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(122)
plt.imshow(edges, cmap='gray')
plt.title('Detected Edges')
plt.axis('off')

plt.show()
```
## Output:
<img width="830" height="432" alt="image" src="https://github.com/user-attachments/assets/1f864a6b-0b81-4989-acce-c62b27543df8" />

## Reslut:
Thus to implement Canny edge detection on an input image using OpenCV and Matplotlib in Python to identify and display its edges was verified successfully.

