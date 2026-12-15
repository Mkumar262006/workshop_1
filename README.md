# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## CODE
```py
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Load the Face Image
faceImage = cv2.imread('photo_me.jpeg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
faceImage.shape
# Replace the eye ROI with the output from the previous section
faceWithGlassesArithmetic[450:500,670:1020]=eyeRoiFinal

# Display the final result
plt.figure(figsize=[20,20]);
plt.subplot(121);
plt.imshow(faceImage[:,:,::-1]);
plt.title("Original Image");
plt.subplot(122);
plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);
plt.title("With Sunglasses");
```
## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

Feel free to fork, contribute, or customize this project for your creative needs!

## Output

<img width="290" height="337" alt="image" src="https://github.com/user-attachments/assets/c72e8083-84e8-45ce-9adb-7716b8ec81fa" />
<img width="347" height="341" alt="image" src="https://github.com/user-attachments/assets/1a14fec6-916f-4b66-a092-a688233f6575" />
<img width="648" height="82" alt="image" src="https://github.com/user-attachments/assets/2e302719-2483-4844-8884-c0040254c67a" />
<img width="290" height="332" alt="image" src="https://github.com/user-attachments/assets/59f5cd73-3dbe-4729-899e-9d604aa7c170" />
<img width="660" height="74" alt="image" src="https://github.com/user-attachments/assets/b4606ee0-527f-4047-8a85-8dfd6f30bf4f" />
<img width="646" height="404" alt="image" src="https://github.com/user-attachments/assets/d3c81b6d-cc10-4d55-8e9b-5c3117db24d3" />



