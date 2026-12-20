# Workshop--1-Adding-Sunglasses-to-Your-Passport-Photo-Using-OpenCV
# Name : DAKSHA C
# register no  :212224230048

## Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

### Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.
### Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations
### How to Use:
- Clone this repository.
- Add your passport-sized photo to the images folder.
- Run the script to see your "cool" transformation!
### Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows

```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the Face Image
faceImage = cv2.imread('Daksha.png')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")

faceImage.shape

#resized_faceImage.shape
faceImage.shape
# Load the Sunglass image with Alpha channel
# (http://pluspng.com/sunglass-png-1104.html)
glassPNG = cv2.imread('Cooler.png',-1)
plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")

# Resize the image to fit over the eye region
glassPNG = cv2.resize(glassPNG,(190,50))
print("image Dimension ={}".format(glassPNG.shape))

# Separate the Color and alpha channels
glassBGR = glassPNG[:,:,0:3]
glassMask1 = glassPNG[:,:,3]

# Display the images for clarity
plt.figure(figsize=[15,15])
plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels');
plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');



# Make a copy of original face
faceWithGlasses = faceImage.copy()

# Resize sunglasses
glassResized = cv2.resize(glassPNG, (350, 92))

# Separate colour channels
glassBGR = glassResized[:, :, :3]

# Convert sunglasses to grayscale
gray = cv2.cvtColor(glassBGR, cv2.COLOR_BGR2GRAY)

# Create mask to remove white background
_, mask = cv2.threshold(gray, 245, 255, cv2.THRESH_BINARY_INV)

# Convert mask into 3 channels
mask = cv2.merge((mask, mask, mask))

# Convert mask to 0 and 1
mask = mask / 255.0

# Set sunglasses position
x = 295
y = 560

h, w = glassBGR.shape[:2]

# Extract face region
roi = faceWithGlasses[y:y+h, x:x+w]

# Apply masking
maskedFace = roi * (1 - mask)
maskedGlass = glassBGR * mask

# Combine images
result = maskedFace + maskedGlass

# Place sunglasses on face
faceWithGlasses[y:y+h, x:x+w] = result.astype(np.uint8)

# Display final result
plt.figure(figsize=(8, 10))

plt.imshow(cv2.cvtColor(faceWithGlasses, cv2.COLOR_BGR2RGB))
plt.title("Daksha - Face with Sunglasses")
plt.axis("off")

plt.show()



```

### OUTPUT:
### Original Face Image

<img width="182" height="242" alt="Screenshot 2026-12-20 213011" src="https://github.com/user-attachments/assets/dae6dbfe-eec8-4e46-9ecf-d92f84f1d893" />


### Sunglass Image


<img width="356" height="162" alt="Screenshot 2026-12-20 213027" src="https://github.com/user-attachments/assets/04ea8d56-9fe0-47ec-a39d-c31252def68d" />



### Image Dimension
<img width="157" height="15" alt="Screenshot 2026-12-20 213041" src="https://github.com/user-attachments/assets/b8b68449-e3af-4b35-b13f-19c2296a558d" />


### Sunglass with colour channel and with alpha channel

<img width="567" height="105" alt="Screenshot 2026-12-20 213059" src="https://github.com/user-attachments/assets/299f12c4-0074-4567-b414-c06533398d76" />


### Image with Sunglass

<img width="306" height="460" alt="Screenshot 2026-12-20 213113" src="https://github.com/user-attachments/assets/3398a805-5c37-4b95-b4f5-f6827f06e6af" />

### RESULT:
Thus, the Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing has been done and verified successfully.
