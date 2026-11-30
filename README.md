# EX-7-RECORD-HOUGH-TRANSFORM
## Name : Kavinaya V
## Register number : 212225230133
##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

## Algorithm
ALGORITHM
1. Import the required libraries such as OpenCV, NumPy, and Matplotlib.
2. Read the input road image using OpenCV.
3. Convert the original image into a grayscale image.
4. Display the original and grayscale images.
5. Apply thresholding to highlight the required regions.
6. Define and apply a Region of Interest (ROI) mask to focus on the road area.
7. Perform edge detection using the Canny algorithm.
8. Apply Gaussian Blur to reduce noise and smooth the image.
9. Use the Hough Transform to detect lane lines.
10. Draw the detected lane lines on the original image.
11. Display the final lane detection output.
---

##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation

---
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the image
image = cv2.imread('road.jpg')

# Step 2: Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Step 3: Display images
plt.figure(figsize=(10,5))
plt.subplot(1,2,1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.subplot(1,2,2)
plt.imshow(gray, cmap='gray')
plt.title("Grayscale Image")
plt.show()

# Step 4: Thresholding
threshold = cv2.threshold(gray, 150, 255, cv2.THRESH_BINARY)[1]

# Step 5: Edge Detection
edges = cv2.Canny(gray, 50, 150)

# Step 6: Gaussian Blur
blur = cv2.GaussianBlur(gray, (5,5), 0)

# Step 7: Hough Transform
lines = cv2.HoughLinesP(edges, 1, np.pi/180, 50,
                         minLineLength=50, maxLineGap=100)

# Step 8: Draw detected lines
line_image = np.zeros_like(image)

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]
        cv2.line(line_image, (x1,y1), (x2,y2), (0,255,0), 5)

output = cv2.addWeighted(image, 0.8, line_image, 1, 0)

# Step 9: Display final output
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.title("Lane Detection Output")
plt.show()
```

##  Expected Output

* Input image
  <img width="767" height="612" alt="Screenshot 2026-11-30 115118" src="https://github.com/user-attachments/assets/ec17e59a-1785-43ae-8ffe-fd725c041bad" />

* Grayscale image
  <img width="760" height="605" alt="Screenshot 2026-11-30 115145" src="https://github.com/user-attachments/assets/7df53d2d-c00f-4cb6-b728-3c45330f39ca" />

* Canny edge Detector
  <img width="762" height="607" alt="Screenshot 2026-11-30 115154" src="https://github.com/user-attachments/assets/1d0a47b6-15a4-4249-9037-fe25d2142489" />

* Result of Hough Transform
  <img width="762" height="610" alt="Screenshot 2026-11-30 115204" src="https://github.com/user-attachments/assets/9dc5c182-c9b9-406a-bd72-d28b808db120" />



---


## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.
