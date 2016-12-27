# Getting started with the examples
You've done it! You've installed the required packages and the model works. Now let's get down to using the model for good. 

**[An iPython (now Jupyter) notebook is available for you to browse](https://github.com/eli-s-goldberg/Praetorius_Goldberg_2016/blob/master/src/examples/NatVsTech_API_example.ipynb)**. 

This file will provide detailed information to explain and supplement the notebook file. If you can't figure out why something is done via the code, which happens all the time, feel free to check here. If you can't find it here, feel free to email the authors. 

If you have trouble loading the dependencies or setting the directory structure, double check below for insight. 

## The right directory structure
The organization of your directory has to mirror that of the examples directory for it to work. If you're having trouble using the API, make sure that your directory structure is exactly as shown. 

```
project
│   Your_NatVsTech_file.py
│
└───databases
│   └───test_data
│       │   TOF_test_data1.csv
│       │   TOF_test_data2.csv
│       │   ...
│   └───training_data
│       │   TOF_training_data1.csv
│       │   TOF_training_data2.csv
│       │   ...
└───output
│   └───data_summaries
│   └───filtered_data
```

## Importing dependencies
Packages help the world go 'round. If you've correctly installed the package correctly, you should have the all of the following dependencies (things your model needs). If you're running the examples from within the cloned directory, you can follow this example directly. 
``` python
import sys
import glob
import fnmatch
import os.path
import pandas as pd
import matplotlib.pyplot as plt

# import API one directory above
from nanogbcdt.DataUtil import DataUtil

sys.path.append(os.path.abspath(os.path.join(os.path.dirname("__file__"),
    os.path.pardir)))
from nanogbcdt.NatVsTech import NatVsTech
from sklearn.model_selection import GridSearchCV
```
Note: ``` from nanogbcdt.DataUtil import DataUtil ``` imports the actual API, called nanogbcdt. Within that file, it imports 'DataUtil', which contains all the functions to manipulate data. If you've somehow messed up the installation of the package, or are using the API's directly without a pip install (i.e., copying the nanogbcdt folder and using the api directly), this call may not work for you. However, simply append the path to the file containing the ```DatUtil.py``` file and ```NatVsTech.py``` files and import the package from the relative path.  


## Setting the directory structure
Default folders to store the outputs of your models have already been created. However, regardless of the system you're using, it's critical to make sure that the directories are generically defined. 

``` python
PARENT_PATH = os.path.abspath(os.path.join(os.path.dirname("__file__"), 
    os.path.pardir))
DATABASES_BASEPATH = os.path.abspath(os.path.join(os.path.dirname("__file__"), 
    'databases'))
IMPORT_TRAINING_DATABASE_PATH = os.path.abspath(
    os.path.join(DATABASES_BASEPATH, 'training_data'))
IMPORT_TESTING_DATABASE_PATH = os.path.abspath(
    os.path.join(DATABASES_BASEPATH, 'test_data'))
OUTPUT_DATA_SUMMARY_PATH = os.path.abspath(
    os.path.join(os.path.dirname("__file__"), 'output'))
```




   