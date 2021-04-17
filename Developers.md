# Prerequisites

- [Download and install latest nightly Slicer](https://download.slicer.org/)
- [Download and install latest Anaconda](https://www.anaconda.com/products/individual#Downloads)
  - Create an environment and install the prerequisite packages using pip:
    - tensorflow (2.1.0)
    - pandas
    - opencv-python
    - girder_client
    - matplotlib
    - scikit-learn
    - pyigtl

# Development

- Checkout AIGT code using Git from: [https://github.com/SlicerIGT/aigt.git](https://github.com/SlicerIGT/aigt.git)
- Add the SlicerAIGT modules to the list of [additional module paths](https://slicer.readthedocs.io/en/latest/user_guide/settings.html#additional-module-paths).

# Contribution

We follow the standard GitHub Flow process. Contributions to the AIGT project are welcome through GitHub pull requests.

# Software release process

SlicerAIGT packages are generated automatically every night from latest code version on master branch and a branch matching the name of the latest Slicer stable branch (e.g., master-48). Exact content can be determined from git hash included in the release package name and content of [AIGT repository](https://github.com/SlicerIGT/aigt/).

Nightly test results are available on Slicer dashboard: [stable](http://slicer.cdash.org/index.php?project=Slicer4), [nightly](http://slicer.cdash.org/index.php?project=SlicerPreview).

# Acknowledgements

This work was supported through CANARIE’s Research Software Program.
