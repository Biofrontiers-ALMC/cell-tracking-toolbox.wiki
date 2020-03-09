Welcome to the **developer documentation** for the **Linear Assignment toolbox**. This documentation is intended to help developers to understand the code of the toolbox. It is expected that you are familiar with [object-oriented programming in MATLAB](https://www.mathworks.com/discovery/object-oriented-programming.html).

[[_TOC_]]

## Class Documentation

* [TrackArray class](TrackArray)
* [LAPLinker class](LAPLinker)

## Development version

1. To get the latest development version of the code, clone the repository using Git
```
git clone git@biof-git.colorado.edu:biofrontiers-imaging/lap-cell-tracker.git
cd lap-cell-tracker
```
2.  Switch to the development branch
```
git checkout dev
```
3. Add the `tbx` directory to the MATLAB path
```
addpath('tbx/')
```

### Directory structure

```
lap-cell-tracker (root)
  |-- build/   - Project file (*.prj) to build the toolbox
  |-- tbx/     - Main toolbox folder
       |-- docs/          - MATLAB documentation
       |-- lap-tracker/   - Classes and code
  |-- tests/   - Testing code
```

## Contributing

We welcome contributions that make the code better. To contribute code to the project:

1. Create a new feature branch
```
git checkout -b my-awesome-feature
```
2. Write your code
3. [Test your code in MATLAB](https://www.mathworks.com/help/matlab/ref/runtests.html)
```
runtests('tests')
``` 
4. When all tests pass, submit a [Merge Request](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html). We will then review and hopefully accept your changes!