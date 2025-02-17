# P2: Building Built in Minutes -- SfM and NeRF

<details>
<summary><b>TABLE OF CONTENTS</b></summary>

- [Introduction](#introduction)
- Further Reading

</details>

This assignment implements a 3D reconstruction application using Structure from Motion (SfM) and Neural Radiance Fields (NeRF), as described in their original works.

> [!IMPORTANT]
> This assignment is based on the following works:
>
> - S. Agarwal, N. Snavely, I. Simon, S. M. Seitz and R. Szeliski, "Building Rome in a day," *2009 IEEE 12th International Conference on Computer Vision*, Kyoto, Japan, 2009, pp. 72-79, doi: 10.1109/ICCV.2009.5459148.
> - R. Hartley and A. Zisserman,  “Epipolar Geometry and the Fundamental Matrix,” in *Multiple View Geometry in Computer Vision*, 2nd ed. Cambridge: Cambridge University Press, 2004.
> - B. Mildenhall, P. P. Srinivasan, M. Tancik, J. T. Barron, R. Ramamoorthi, and R. Ng, “NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis,” in *Computer Vision – ECCV 2020*, A. Vedaldi, H. Bischof, T. Brox, and J.-M. Frahm, Eds. Cham: Springer International Publishing, 2020, pp. 405–421.

## Introduction
In the [[previous project|P1: MyAutoPano]], we stitched multiple images together into a single panorama. This was done by identifying all the images that had 30-50% of their areas match along common features. In this assignment, we'll be applying the same concept to stitch together 3D representations of the 2D images, reconstructing a 3D scene and estimating the possible poses a camera must've been in to shoot the given images.

## Further Reading

- 