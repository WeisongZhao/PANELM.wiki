This part will introduce the basic usage of the PANEL MATLAB library.

## Basic usage

There are three subfolders in the PANELM folder: `Utils`, `RSM`, and `fSNR`, in which the `RSM` is for 
resolution scaled error mapping feature; `fSNR` is for rFRC mapping feature; and `Utils` is for PANEL 
merging. The `PANEL.m` in the main folder is the major function for applying PANEL.

- Simplest usage: input only two SR images

```matlab
[FRCMap, PANELs] = PANEL(stackSR);
```
- Simplest usage: input not only two SR images, but also the corresponding LR images

If the corresponding tasks satisfy both two conditions, i.e., (i) belonging to 2D data and (ii) existing a wide-field reference, the RSM can be included in the PANEL error map.

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'LRstack',stackLR);
```

## Parameters

- Advanced usages: modify configurations corresponding to the data

```matlab
%LRstack               |  the corresponding LR input {default: zeros(size(SRstack))}
%lowdose               |  whether the input LR is under low SNR {default: false}
%preblur2LR            |  the pre Gaussian filter size on the input LR {default: 3}
%pixelSize             |  pixel size in micron {default: 0.0325}
%boundaryintensity     |  background intensity (0~255 range, 8bit) {default: 5}
%EnableRSM             |  if estimate the RSM {default: true}
%IS3D                  |  if the input SR is 3D {default: false}
%-----------rFRC----------------
%driftCorrection       |  if do drift correction {default: false}
%blocksize             |  rFRC block size {default: 64}
%skip                  |  skip size to accelerate {default: 1}
%enableSingleFrame     |  whether enable single frame FRC {default: false}
%IF_adaptive_boundary  |  whether adaptive background threshold {default: false}
%boundary              |  whether calculate background {default: true}
%amedianfilter         |  whether do adaptive filter after rFRC mapping {default: true}
%EnableOstu            |  whether enable otsu filter in PANEL merging {default: true}
```
There are a few parameters can be routinely useful for a general usage:

- `LRstack`, a wide-field reference input for the RSM estimation. 

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'LRstack',stackLR);
```

- `pixelSize`, pixel size of your image (in μm). 

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'LRstack',stackLR,'pixelSize',20/1000);
```

- `boundaryintensity`, background threshold (in 8bit scale, 0~255). 

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'LRstack',stackLR,'pixelSize',20/1000,'boundaryintensity',15);
```

- `skip`, skip size to accelerate (`1~4` is recommended for `1~16` times faster running time). 

```matlab
[FRCMap, PANELs, RSM, absolute_value, SR_convolve_rsf] = PANEL(stackSR,'LRstack',stackLR,'pixelSize',20/1000,'boundaryintensity',15,'skip',2);
```

- ATTENTION: 
The 3D dataset should be pre-normalized as [0~1], and slice-by-slice as input of PANEL.

```matlab
stack3DSRodd = imreadstack('Your 3D DATA-odd.tif');
stack3DSReven = imreadstack('Your 3D DATA-even.tif');
stack3DSReven = stack3DSReven./max(stack3DSReven(:));
stack3DSRodd = stack3DSRodd./max(stack3DSRodd(:));
for i = 1:size(stack3DSRodd,3)
    stackSR(:,:,1) = stack3DSReven(:,:,i);
    stackSR(:,:,2) = stack3DSRodd(:,:,i);
    [FRCMap(:,:,i), PANELs(:,:,i), RSM(:,:,i), absolute_value(:,i), SR_convolve_rsf(:,:,i)] = PANEL(stackSR,'pixelSize',20/1000,'boundaryintensity',15);
end
```

## An example

- Provided example: High-density 2D-SMLM challenge 
```matlab
%% read data
stackSR = imreadstack('HDSMLM_20nmpixel_background_15.tif');
stackLR = imreadstack('HDWF.tif');

%% PANEL mapping
[FRCMap,PANELs,RSM,absolute_value,SR_convolve_rsf]...
= PANEL(stackSR,'LRstack',stackLR,'pixelSize',20/1000, ...
'boundaryintensity',15,'EnableOtsu',false);

%% visualization
figure(1);suptitle('RAW INPUT DATA');
subplot(1,2,1);imshow(stackLR(:,:,1),[]);title(['Low resolution']);
subplot(1,2,2);imshow(stackSR(:,:,1),[],'color',hot);title(['SMLM result']);
figure(2);suptitle('PANELM - Pixel-level ANalysising of Error Locations with MATLAB');
subplot(1,3,1);imshow(RSM,[],'color',RSMerrorlut);title(['RSM']);
h = colorbar('South');h.Label.String = '(a.u.)';set(h,'Color',[1 1 1]);
subplot(1,3,2);imshow(FRCMap,[0 256],'color',sjet);title(['rFRC map']);
h = colorbar('South');h.Label.String = '(nm)';set(h,'Color',[1 1 1]);
subplot(1,3,3);imshow(PANELs);title(['Full PANEL']);
```

![PANELM](https://user-images.githubusercontent.com/38429821/184358952-b2806aa1-fd80-4e9a-906f-c4519d85e4e9.png)

Here you can find the example dataset, [HDSMLM_20nmpixel_background_15.tif](https://github.com/WeisongZhao/PANELM/releases/download/v0.4.5/HDSMLM_20nmpixel_background_15.tif), and its [HDWF.tif](https://github.com/WeisongZhao/PANELM/releases/download/v0.4.5/HDWF.tif).