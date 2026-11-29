# OPENING-AND-CLOSING

## Developed By:

### Name : Chandru M

### Reg No : 212224230041



## Aim


To implement Opening and Closing using Python and OpenCV.

## Software Required


1. Anaconda - Python 3.7
2. OpenCV


## Algorithm:
### Step1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step2:

Create a blank image and display the text "Chandru" using cv2.putText().

### Step3:

Create a 3×3 kernel using np.ones().

### Step4:

Perform Opening (erosion followed by dilation) and Closing (dilation followed by erosion) using cv2.morphologyEx().

### Step5:

Display the input image, opening result, and closing result using Matplotlib with suitable titles.

 
## Program:

``` Python

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Chandru', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)


# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)


# Display the result of Opening
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')


```
## Output:

### Display the input Image

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/fbc6d7a5-c1d1-4226-8e6b-3f749d9a2238" />


### Display the result of Opening

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/77e36513-c7c0-43a2-ae77-6c84b00f2644" />


### Display the result of Closing

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/53d9a812-b39a-428b-bdc3-d64655c7b811" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
