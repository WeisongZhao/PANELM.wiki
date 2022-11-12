## Reconstruction evaluation against ground-truth

The rFRC map can also be treated as a generalized metric, similar to the structural similarity (SSIM), further quantifying the difference between the reconstruction and ground truth.

```matlab
stackSR(:,:,1) = imreadstack('groundtruth.tif');
stackSR(:,:,2) = imreadstack('reconstruction.tif');
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'pixelSize',20/1000,'boundaryintensity',15);
```
![sl4-4](https://user-images.githubusercontent.com/38429821/190902979-648eb240-9b2b-43c5-906f-ca0f63db0dbb.png)

## Single frame rFRC mapping 

### In optical imaging
Following [Koho, S. et al.](https://www.nature.com/articles/s41467-019-11024-z), we also provide a single-frame rFRC strategy, considering the image pixels are sampled independently.

The user can directly use it through API:

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(ImageSR,'enableSingleFrame',true);
```

### In learning-based applications
We add two independent Gaussian noises to the original input images for artificially creating two frames as the input pair (Supplementary Fig. 16b). Then, after the DNNs reconstruct these two input images individually, the resulting two output images are used to calculate the rFRC map following the same procedure. When the independent Gaussian noise is added into the input image, these small perturbations may profoundly change the deep neural network reconstructions.

The user can directly create the image pair using following scripts:

```matlab
clear;
input = imreadstack('488_MITOTRACKER GREEN_11-1.tif');
for i = 1 : 2 : 10
    inputv1 = double(input) + rand(size(input))*i*max(input(:))/100;
    inputv2 = double(input) + rand(size(input))*i*max(input(:))/100;
    imwritestack((inputv1), ['488_MITOTRACKER GREEN_11-Gaussian',num2str(i),'percent-v1.tif'])
    imwritestack((inputv2), ['488_MITOTRACKER GREEN_11-Gaussian',num2str(i),'percent-v2.tif'])
end
```

For determination of the added noise amplitude, we tested the single-frame rFRC maps in images corrupted with noises of different amplitudes. Small noise amplitudes cannot disturb the network predictions to detect the holistic view of uncertainty (black areas in 1% ~ 7%). Once the noise amplitude is capable of probing the overall uncertainty distribution of the predictions (9%), we stop increasing the noise amplitude and choose this noise level as a proper amplitude to generate two frames for our rFRC mapping.

![sl17](https://user-images.githubusercontent.com/38429821/190862578-5a8b3278-add0-44be-b589-cc6426657e44.png)


## Using 1/7 hard threshold for MINFLUX images
Because the MINFLUX images are commonly generated with a two-step filter, the image contains limited structural content, inducing large distance between the image-pair. Plus to avoid conservative resolution estimation, we recommend the 1/7 threshold for evaluating MINFLUX data.

- `mapping0143`, whether use 1/7 threshold (recommended for the two-step filtered MINFLUX image). 

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'pixelSize',20/1000,'boundaryintensity',15,'mapping0143',true);
```