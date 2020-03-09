The purpose of this toolbox is to track objects in time-lapse microscope images. The toolbox is implemented using the Linear Assignment framework using the [method described by Khuloud Jaqaman](https://www.nature.com/articles/nmeth.1237).

Several changes have been made:
* The toolbox uses the Jonker-Volgenant algorithm to solve the assignment
* We have added a score calculation to compute percent of overlapping pixels