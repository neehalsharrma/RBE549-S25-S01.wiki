# HW1: My AutoCalib

<details>
<summary><b>TABLE OF CONTENTS</b></summary>

- [Introduction to Camera Calibration](#introduction-to-camera-calibration)
- [Initial Parameter Estimation](#initial-parameter-estimation) 
- [Non-linear Geometric Error Minimization](#non-linear-geometric-error-minimization)
- [Further Reading](#further-reading)

---

</details>

This assignment implements an automatic way to perform efficient and robust camera calibration, using a planar checkerboard pattern to generate a camera calibration matrix $K$ for a given camera.

> [!IMPORTANT]
> <details>
> <summary>This assignment is based on the following works:</summary>
> 
> - Z. Zhang, "A flexible new technique for camera calibration," in *IEEE Transactions on Pattern Analysis and Machine Intelligence*, vol. 22, no. 11, pp. 1330-1334, Nov. 2000, doi: 10.1109/34.888718.
> 
> </details>

## Introduction to Camera Calibration

Geometric camera calibration, also referred to as camera resectioning, estimates the parameters of a lens and image sensor of an image or video camera. You can use these parameters to correct for lens distortion, measure the size of an object in world units, or determine the location of the camera in the scene. These tasks are used in applications such as machine vision to detect and measure objects. They are also used in robotics, for navigation systems, and 3-D scene reconstruction.

### Camera Perspective Projection Model

A camera captures a 3D world through a 2D sensor -- thus, we first need to model the way the camera sees the world to accurately translate between the two sets of coordinates. This is represented

> TODO: Complete

## Initial Parameter Estimation

## Non-linear Geometric Error Minimization

## Further Reading

- [MathWorks: What is Camera Calibration?](https://www.mathworks.com/help/vision/ug/camera-calibration.html)
- [OpenCV: Camera Calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)