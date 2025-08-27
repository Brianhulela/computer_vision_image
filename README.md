# Foundations of Computer Vision: Pixels, Grayscale, and Color Channels

Explore how computers "see" images by understanding pixels, grayscale, and RGB color channels. This repository provides visual explanations for beginners to grasp the fundamentals of computer vision.

---

## Overview

- **What Is an Image?**  
  Images are made up of tiny dots called **pixels**. Each pixel contains numeric values representing brightness or color. Computers interpret these numbers to process and analyze images.  

  > ![Zoomed Pixels](images/zoomed_pixels.png)  
  *Visual: Original image alongside a zoomed-in section showing individual pixels.*

- **Images as Numbers**  
  Each pixel in a grayscale image has a value from 0 (black) to 255 (white). Seeing images as numbers is the foundation for all computer vision operations.  

  > ![Grayscale Numbers](images/10x10_gray_numbers.png)  
  *Visual: A small 10x10 grayscale image next to a table of pixel values.*

- **Color Images and RGB Channels**  
  Color images use the RGB model, where each pixel has three values representing Red, Green, and Blue intensities. Separating these channels helps in understanding how color contributes to the image.  

  > ![RGB Channels](images/color_channels.png)  
  *Visual: Original image alongside its red, green, and blue channels.*

- **Cropping and Focusing on Details**  
  Cropping allows you to focus on a specific section of an image, making it easier to analyze details at the pixel level.  

  > ![Cropped Section](images/zoomed_in.png)  
  *Visual: Original image with a box highlighting the cropped area and a zoomed-in version showing pixels.*

---

## Key Takeaways

- Images are grids of **pixels**, each represented by numeric values.  
- **Grayscale images** store intensity only; **RGB images** store three color values per pixel.  
- Visualizing pixels and color channels helps beginners understand how computers interpret images.  
- Cropping and zooming reveal how computers analyze small regions of an image.

---

This repository provides a foundation for exploring more advanced computer vision concepts like filtering, thresholding, and object detection.
