# WORKSHOP 3 – Canny Edge Detection

## NAME : BAVYA SRI B
## REG NO : 212224230034

## Aim

To write a Python program using OpenCV and NumPy to perform edge detection on an input image using the Canny Edge Detection algorithm. The program identifies significant edges in an image by applying noise reduction, gradient calculation, non-maximum suppression, double thresholding, and edge tracking by hysteresis.

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image using `cv2.imread()`.

### Step 3:
Display the original image using Matplotlib.

### Step 4:
Convert the input image from BGR to grayscale using `cv2.cvtColor()`.

### Step 5:
Apply Gaussian Blur to the grayscale image to reduce noise and unwanted details.

### Step 6:
Perform Canny Edge Detection using `cv2.Canny()` with suitable lower and upper threshold values.

### Step 7:
Identify significant edges by applying gradient-based edge detection and thresholding.

### Step 8:
Display the grayscale image and the detected edges.

### Step 9:
Compare the original image with the final edge-detected image.

## Program

### Developed By

Name: BAVYA SRI B  
Register No: 212224230034

```python
import cv2
import matplotlib.pyplot as plt
img = cv2.imread(r"D:\Screenshots\Bavya sri 1.png",cv2.IMREAD_GRAYSCALE).
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150)
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```
## Output

<img width="922" height="542" alt="image" src="https://github.com/user-attachments/assets/a80c7378-0070-4da3-9209-2b17dcf45570" />

## Result

Thus, Canny Edge Detection is successfully performed on the input image using OpenCV and NumPy. The algorithm detects significant edges and boundaries in the image by reducing noise, calculating intensity gradients, and applying thresholding techniques to obtain the final edge-detected output.
