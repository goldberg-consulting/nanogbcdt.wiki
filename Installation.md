# Installation 

As the PyPi package is not yet ready for prime time, the following should be done. The steps are provided below and should be followed carefully. Note that the code should work in either python 2.7.x or 3.x. However, 3.5.2 is preferred, as it is easier to make a virtual environment with matplotlib. 

1. Browse to the terminal and clone the repository to your computer and enter the following: 
  
  ``` git clone https://github.com/eli-s-goldberg/nanogbcdt.git ```

2. (optional) Initialize and activate a new virtual environment (3.5.2). 
This can be done in an IDE (e.g., pycharm), or via the terminal.
  1. Succinct direction can be found here [Setting up and using Python3 Virtualenv](https://gist.github.com/evansneath/4582716)

3. Browse to the folder containing the directory ```nanogbcdt``` and provide the following command in the terminal to load all the package dependencies: 

  ```sudo pip install -e \nanogbcdt```

This will install a package called ```NatVsTech```. The package can then be imported as follows: 

```python 
#import
from nanogbcdt.DataUtil import DataUtil
from nanogbcdt.NatVsTech import NatVsTech

```
In the future, when the development for this package has reached a pareto point, it will be hosted via PyPi, enabling it to be simply installed via the pip command.