# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun and creative computer vision project that adds sunglasses to passport-style photographs using Python and image processing techniques.

This project demonstrates how to overlay sunglasses onto a face image using OpenCV, NumPy, and arithmetic operations. It uses Region of Interest (ROI) extraction, image resizing, masking, and image blending to achieve the final output.

## Features

- Adds sunglasses to a face photograph.
- Uses Region of Interest (ROI) to identify the eye area.
- Resizes sunglasses to fit the selected region.
- Uses image masking to remove the light background.
- Applies arithmetic operations to combine two images.
- Displays the original and modified images side by side.
- Allows customization of sunglasses position and size.

## Technologies Used

- **Python** – Main programming language.
- **OpenCV (cv2)** – Image reading, resizing, cropping, masking, and blending.
- **NumPy** – Array manipulation and image arithmetic.
- **Matplotlib** – Image visualization.

## Project Structure

```text
Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look/
│
├── images/
│   ├── photo_me.jpeg
│   └── sunglass.jpg
│
├── main_sunglass.ipynb
│
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install opencv-python numpy matplotlib
```

## Implementation

### 1. Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

### 2. Load the Face and Sunglasses Images

```python
faceImage = cv2.imread("images/photo_me.jpeg")
glasses = cv2.imread("images/sunglass.jpg")
```

### 3. Resize and Position the Sunglasses

The sunglasses are resized to fit the eye region. Their position is adjusted using the x and y coordinates.

### 4. Extract the Eye Region (ROI)

The eye region is extracted from the original face image using NumPy array slicing.

### 5. Apply Image Masking

A binary mask is created using thresholding to separate the dark sunglasses from their light background.

### 6. Perform Arithmetic Operations

The original eye region and sunglasses image are combined using bitwise operations and image blending.

### 7. Replace the Eye ROI

The processed sunglasses region is placed back into the original face image to generate the final output.

### 8. Display the Final Result

```python
plt.figure(figsize=[20,20])

plt.subplot(121)
plt.imshow(faceImage[:,:,::-1])
plt.title("Original Image")

plt.subplot(122)
plt.imshow(faceWithGlassesArithmetic[:,:,::-1])
plt.title("With Sunglasses")

plt.show()
```

## Output
<img width="1097" height="530" alt="image" src="https://github.com/user-attachments/assets/5ce744e9-02bc-4fae-af43-8155ec9b4e8b" />




## Applications

- Learning fundamental image processing techniques.
- Understanding Region of Interest (ROI) extraction.
- Practicing image arithmetic and masking.
- Exploring image overlay techniques using OpenCV.
- Experimenting with creative photo transformations.

## Future Improvements

- Automatic face and eye detection.
- Automatic sunglasses positioning using facial landmarks.
- Support for transparent PNG sunglasses.
- Multiple sunglasses styles and customization.
- Improved alignment for different face sizes and angles.

## Conclusion

Sturdy Octo Disco demonstrates how basic computer vision techniques can be used to create an interesting image transformation. By combining OpenCV, NumPy, ROI extraction, masking, and arithmetic operations, sunglasses can be overlaid onto photographs.

Feel free to fork, explore, and customize the project!
