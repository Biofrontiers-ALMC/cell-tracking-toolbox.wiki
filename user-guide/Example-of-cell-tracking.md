# Example of cell tracking

This document will walk you through a full example of the image analysis
pipeline and how the classes in this toolbox fit in. For this example, we will
look at tracking bacteria growing under a microscope.

[[_TOC_]]

## Prerequisites

* MATLAB R2016a or later with the Image Processing Toolbox [installed](https://www.mathworks.com/matlabcentral/answers/101885-how-do-i-install-additional-toolboxes-into-an-existing-installation-of-matlab)
* The Linear Assignment toolbox is [installed](user-guide/getting-started#installation)
* Download the example image file [celldemo.tif](uploads/57afa11c3e96b9e0825b4c2b03350384/celldemo.tif)

The example file is a timelapse image showing two doublings of a cyanobacteria
cell. We thank the [Cameron Lab](https://www.colorado.edu/lab/cameron/) for providing the cells to make this image.

## Glossary

* *Segmentation* - Identification of cells in the image

## Overview

After reviewing this document, you will be able to:

1. Write code to segment the cells in a single frame
2. Decide on parameters for tracking the objects using `LAPLinker`
3. Generate an output video file to validate the tracking
4. Plot the length of a cell over time
5. Plot a family tree of the cell

## Step-by-step

### Set up

1. Create a new folder in your MATLAB directory and change your working directory
   to that folder
   ```matlab
   mkdir exampleLAPLinker
   cd exampleLAPLinker
   ```
2. Download and copy the demo image file into this directory
3. Start a new script
   ```matlab
   edit exampleCells.m
   ```
4. Copy or type the following commands into the script

### Segmenting the cells

> Tip: To get help on a particular function, use `help function_name`. For
> example, `help imread`.

To identify the cells in this image, we will use a simple [intensity
thresholding
algorithm](https://en.wikipedia.org/wiki/Thresholding_(image_processing)). The
basic principle is to identify a threshold intensity that uniquely identifies
cells in the image.

1. Read and display the first frame of the image using [`imwrite`](https://www.mathworks.com/help/matlab/ref/imwrite.html):
   ```matlab
   I = imread('celldemo.tif');
   imshow(I, [])
   ```
2. Use the datatips tool to determine a suitable threshold.

   ![Datatip demo](../img/datatip.gif)

   For this example, since the cells have a dark border, it is easier to set a
   maximum threshold value. We will choose `1.65e4` for this example.
3. Generate a mask (a binary image where true/white pixels indicate a cell and
   false/black pixels indicate the background)
   ```matlab
   mask = I < 1.65e4;
   ```
4. Fill in the interior of the cell using `imfill`
   ```matlab
   mask = imfill(mask, 'holes');
   ```

5. We want the edge of the cell to be smooth, so use [morphological opening](https://homepages.inf.ed.ac.uk/rbf/HIPR2/open.htm)
   ```matlab
   mask = imopen(mask, strel('disk', 3));
   ```

6. Thicken the cell masks to get a better fit
   ```matlab
   mask = bwmorph(mask, 'thicken', 3);
   ```

7. Remove any objects less than 300 pixels
   ```matlab
   mask = bwareaopen(mask, 300);
   ```

6. Display the mask to check
   ```matlab
   imshow(mask)
   ```

### Measuring cell properties

Once we have a mask, we can use MATLAB's ``regionprops`` function to measure
data about the cell. For this example, we will measure the center coordinate
(`centroid`) and the length of the cell (`MajorAxisLength`).

For tracking, since these cells are relatively stationary within the image, we
can use the overlapping pixels metric to link them. To do so, we also need to
get a list of pixels in the cell (`PixelIdxList`).

Putting it all together, we get:
```matlab
data = regionprops(mask, 'Centroid', 'PixelIdxList', 'MajorAxisLength');
```

### Separating clusters of cells

As the cells grow and divide, it will be necessary to separate the different cells. For
example, try reading in and segmenting frame 10.

   ```matlab
   I = imread('celldemo.tif', 10);

   mask = I < 1.65e4;
   mask = imfill(mask, 'holes');
   mask = imopen(mask, strel('disk', 3));
   imshow(mask)
   ```

MATLAB will treat connected regions in the mask as a single object, so we have
to split the cells apart. To do so, we will use a technique called a **watershed
transform**.

MATLAB has a great explanation of the algorithm [here](https://www.mathworks.com/company/newsletters/articles/the-watershed-transform-strategies-for-image-segmentation.html).

We can follow the steps outlined in the documentation for the [watershed
function](https://www.mathworks.com/help/images/ref/watershed.html):

   ```matlab
   %Compute the distance transform
   dd = -bwdist(~mask);
   dd(~mask) = -Inf;

   %Perform an h-minima transform to suppress minima 
   %with a depth less than 1. This will prevent
   %oversegmentation (cell divided into too many)
   %separate objects
   dd = imhmin(dd, 1);
   LL = watershed(dd);

   %Update the mask
   mask(LL == 0) = 0;
   ```

Checking the final mask should show that there are now two objects clearly
separated by a line.
```matlab
imshow(mask)
```

### Setting up object tracking

1. Create a new LAPLinker object
   ```matlab
   %Create a LAPLinker object
   L = LAPLinker;
   ```

2. Set up tracking parameters

   ```matlab
   %Set up the tracking parameters to use overlapping pixels
   L.LinkedBy = 'PixelIdxList';
   L.LinkCostMetric = 'pxintersect';
   L.LinkScoreRange = [1 12];
   L.TrackDivision = true;
   L.DivisionParameter = 'PixelIdxList';
   L.DivisionScoreMetric = 'pxintersect';
   L.DivisionScoreRange = [1 12];
   L.MinFramesBetweenDiv = 5;
   ```

   Here we are setting up the object to link objects by the number of overlapping
   pixels in each frame, as well as tracking division using the same metric. After
   division, each cell must grow for a minimum of 5 frames before dividing again.

   Please see [configuring LAPLinker](configuring-laplinker) for more
   details on these parameters.

3. Insert the code into a for loop.

   Now that we have the foundation of the code, we can create a for loop to loop
   over each frame of the image. Note that the example image has 17 frames.

   The full code is posted below. Here, we show a minimal version with
   comments showing where the different parts of the code would go. However,
   note the position where `assignToTrack` is called.

   ```matlab
   %Create a LAPLinker object
   L = LAPLinker;

   %Set up the tracking parameters
   L.LinkedBy = 'PixelIdxList';
   %...etc.

   %Process each frame
   for iT = 1:17
    
      %Read in image
      I = imread('demo_cell.tif', iT);
    
      %Segment the cells
      mask = mask = I < 1.65e4;
      %...etc.
    
      %Measure data
      data = regionprops(mask, 'Centroid', 'PixelIdxList', 'MajorAxisLength');
    
      %Assign the data to tracks
      L = assignToTrack(L, iT, data);

   end
   ```

### Visualizing the tracking results

Visualizing tracking results is one way to validate that the code is operating
as expected. The following describes how to generate an output showing both the
cell, an outline of the mask, and the object IDs.

1. Compute the perimeter of the mask
   ```matlab
   maskPerimeter = bwperim(mask);
   ```
2. Make the line thicker by
   [dilating](https://homepages.inf.ed.ac.uk/rbf/HIPR2/dilate.htm) the perimeter
   mask
   ```matlab
   maskPerimeter = imdilate(maskPerimeter, ones(2));
   ```
3. We want to display the outlines in green, so generate an RGB matrix
   ```matlab
   maskDisplay = cat(3, zeros(size(maskDisplay)), maskDisplay, zeros(size(maskDisplay)));
   ```
4. Generate a composite image of both image and mask
   ```matlab
   Iout = double(imfuse(imadjust(I), maskDisplay, 'blend'));
   Iout = uint8(Iout ./ max(Iout(:)) * 255);
   ```
    
5. Label the tracks. Since we only want to look at tracks which are in the
   current frame, we can use the `activeTrackIDs` property.
   ```matlab
    %Insert the IDs of active tracks
    for iActive = L.activeTrackIDs
        trackData = getTrack(L, iActive);
        Iout = insertText(Iout, trackData.Centroid(end, :), trackData.ID, ...
            'BoxOpacity', 0, 'TextColor', 'white', 'AnchorPoint', 'Center');
    end
   ```
6. Show the image
   ```matlab
   imshow(Iout)
   ```

## Putting it all together

We have now covered all the basic concepts. The following is the full code
listing of the example. You can copy and paste the code as a new script.

```matlab
%Create a LAPLinker object
L = LAPLinker;

%Set up the tracking parameters to use overlapping pixels
L.LinkedBy = 'PixelIdxList';
L.LinkCostMetric = 'pxintersect';
L.LinkScoreRange = [1 12];
L.TrackDivision = true;
L.DivisionParameter = 'PixelIdxList';
L.DivisionScoreMetric = 'pxintersect';
L.DivisionScoreRange = [1 12];
L.MinFramesBetweenDiv = 5;

for iT = 1:17
    
    %Read in image
    I = imread('demo_cell.tif', iT);
    
    %Segment the cells
    thLvl  = 1.65e4;
    
    %Compute mask and fill holes
    mask = I < thLvl;
    mask = imopen(mask, strel('disk', 3));
    mask = imfill(mask, 'holes');
    
    %Separate the cell clumps using watershedding
    dd = -bwdist(~mask);
    dd(~mask) = -Inf;
    dd = imhmin(dd, 1);
    LL = watershed(dd);
    mask(LL == 0) = 0;
    
    mask = bwmorph(mask, 'thicken', 3);
    mask = bwareaopen(mask, 300);
        
    %Measure data
    data = regionprops(mask, 'Centroid', 'PixelIdxList', 'MajorAxisLength');
    
    %Assign the data to tracks
    L = assignToTrack(L, iT, data);
    
    %Generate an output image to validate
    maskDisplay = imdilate(bwperim(mask), ones(2));  %Get outline of the cells
    maskDisplay = cat(3, zeros(size(maskDisplay)), maskDisplay, zeros(size(maskDisplay)));
    
    Iout = double(imfuse(imadjust(I), maskDisplay, 'blend'));
    Iout = uint8(Iout ./ max(Iout(:)) * 255);
    
    %Insert the IDs of active tracks
    for iActive = L.activeTrackIDs
        trackData = getTrack(L, iActive);
        Iout = insertText(Iout, trackData.Centroid(end, :), trackData.ID, ...
            'BoxOpacity', 0, 'TextColor', 'white', 'AnchorPoint', 'Center');
    end
    
    %Write the output as a GIF
    [imind, cm] = rgb2ind(Iout,256); 
    if iT == 1
        imwrite(imind, cm, 'output.gif', 'Loopcount',inf, 'DelayTime', 0.2);
    elseif iT == 17
        %Write a longer time delay for the last frame
        imwrite(imind, cm, 'output.gif', 'writeMode', 'append', 'DelayTime', 1);
    else
        imwrite(imind, cm, 'output.gif', 'writeMode', 'append', 'DelayTime', 0.2);
    end
    
end
```

This code should produce an output GIF that looks like:

![Tracked cells](../img/output.gif)