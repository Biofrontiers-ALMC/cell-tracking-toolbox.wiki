The purpose of this toolbox is to track objects in time-lapse microscope images. The toolbox is implemented using the Linear Assignment framework using the [method described by Khuloud Jaqaman](https://www.nature.com/articles/nmeth.1237).

## The image analysis pipeline

![Image analysis pipeline](img/imganalysispipeline.png)

A typical image analysis pipeline is shown in the figure above. This toolbox assists with the third step: object tracking. This means that you will need to write your own object detection (or segmentation), as well as data measurement code (or use ``regionprops`` in MATLAB).










## Introduced changes

This toolbox was written from scratch based on the Nature Methods paper above. However, several changes have been made:

* The toolbox uses the Jonker-Volgenant algorithm to solve the assignment
* We have added a score calculation to compute percent of overlapping pixels

## Help!

If you need help using the code, please send us a ticket at [biof-imaging@colorado.edu](mailto:biof-imaging@colorado.edu).

If you found a bug, please submit a report on the [Issue Tracker](https://biof-git.colorado.edu/biofrontiers-imaging/lap-cell-tracker/issues)

## Acknowledging the facility

If you use this toolbox, we would appreciate an acknowledgement in your publication/presentation. You can find a sample acknowledgement below. If your work ends up being published, please [let us know](mailto:biof-imaging@colorado.edu). This helps us provide reliable measures of impact to report to funders and increase our competitiveness for future grants.

Sample statement

> This [publication/report] was made possible by analysis code provided by the BioFrontiers Advanced Light Microscopy Core.

