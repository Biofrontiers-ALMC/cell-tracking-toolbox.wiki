# Home

Welcome to the Linear Assignment Tracking toolbox wiki!

The Linear Assignment Tracking Toolbox implements `LAPLinker`, a MATLAB class to track moving
objects in a timelapse video. It is based on the linear assignment framework,
first described by [Jaqaman et al. in Nature
Methods](https://doi.org/10.1038/nmeth.1237). The toolbox also implements a data
class `TrackArray` to hold time-series data.

`LAPLinker` is designed to be used in a typical image analysis pipeline.

```matlab
%Initialize the LAPLinker object
linker = LAPLinker;

for frame = 1:numFrames

    %Read in current frame
    %Segment objects of interest
    %Measure properties of each object (e.g. intensity, size)
   
    %Link objects
    linker = assignToTrack(linker, frame, data);

end

%Get the TrackArray for data analysis
trackData = linker.tracks;
```

## Documentation

* [Getting started](user-guide/getting-started) - *Download, installation,
  and basic tasks*
* [Contents](user-guide/contents) - *List of all user documentation*
* [Index](user-guide/index) - *List of classes, methods, and terminology*

## Bug report and Feature requests

Please submit any bug report or ideas for features on the [Issues
Board](https://biof-git.colorado.edu/biofrontiers-imaging/lap-cell-tracker/issues)
or send us an email at biof-imaging@colorado.edu.

For bug reports, please provide enough details to reproduce the error, including
details of external files used. If possible, please include a minimal example
that produces the error and post that. Please also include the full error message at
the end of the report.

## Contributer Guide

If you are interested in contributing to the code, this section is for you.

* [Developer's Guide](dev-guide)

## License and acknowledging the project

We would appreciate an acknowledgement in your publications or presentations. An
example acknowledgement statement is:

> This project uses the Linear Assignmene Tracking toolbox developed by Dr. Jian
> Wei Tay of the BioFrontiers Advanced Light Microscopy Core at the University
> of Colorado Boulder.

We also ask that you send us an email at biof-imaging@colorado.edu so we can
keep track of usage stats. This helps us in reporting and securing funding for
the facility.

This project is provided under the [MIT License](https://biof-git.colorado.edu/biofrontiers-imaging/lap-cell-tracker/blob/master/LICENSE.md).