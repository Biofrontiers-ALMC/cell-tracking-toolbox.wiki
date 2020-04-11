# The linear assignment framework

In the linear assignment framework, each cell is assigned a score that represent the probability that it is the same cell detected in the previous frame. These scores can be either distance between centroid positions (a.k.a. nearest-neighbor tracking) or the ratio of overlapping pixels. In the latter, to get a score for the degree of overlap, we use the ratio of the number of intersecting pixels with the number of union pixels, as shown in Fig. X. This scoring method works well since PCC 7002 is non-motile. 

![Image analysis pipeline](img/LAPmatrix.png)

Once the scores for each cell is computed, the linear assignment is carried out and each cell in the current frame is either assigned as part of an existing track or a new track is created. Scores are also provided for cells in previous frames that might be lost (i.e. tracking should stop), due to drifting out of the field of view or being obscured by another cell. The outcomes are solved by minimizing the total cost of the assignments. 


Cell division was tested for during the tracking process when new tracks are created. Again, we used the overlap score to determine if division occurred (i.e. if two cells overlapped at least 40% or more with the same mother cell in the previous frame).

In the original publication, the centroid position was used to identify each cell. However, we found this method problematic as cyanobacteria cells are cylindrical, which meant that the algorithm occasionally confused parallel neighboring cells. We therefore used the ratio of overlapping pixels between frames instead. 

## Introduced changes

This toolbox was written from scratch based on the Nature Methods paper above. However, several changes have been made:

* The toolbox uses the Jonker-Volgenant algorithm to solve the assignment
* We have added a score calculation to compute percent of overlapping pixels