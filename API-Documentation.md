# API Documentation
The api is not super hard to use, but can be tricky. After you've successfully installed the model and tested it, feel free to browse the functions here to help you understand how the whole thing works. 

## Prepping and cleaning the data

### Visualizing and understanding the data
[Time-of-flight (TOF)](http://www.tofwerk.com) mass analyzers are capable of recording the complete isotopic spectra during the detection of a single particle [TOF explanation]. As a result TOF data consists of a time (realtime or RT) and the isotope hits for each isotope. 

#### What does TOF data look like from a _natural_ source? 
Great question. Let's look. A selection of elements are shown in the table below from a sample taken from an unknown location (i.e., not a purely natural or engineered).  

| RT    | 25Mg  | 55Mn   | 59Co  | 139La  | 140Ce  | 141Pr | _ | 238U  |
|-------|-------|--------|-------|--------|--------|-------|---|-------|
| 0.073 | 0     | 1.162  | 0     | 24.809 | 53.723 | 0.571 | _ | 0     |
| 0.298 | 0     | 1.9    | 0.538 | 15.571 | 43.285 | 7.481 | _ | 1.119 |
| 1.247 | 0     | 0      | 0     | 7.305  | 14.567 | 1.276 | _ | 0     |
| 2.395 | 0     | 0      | 3.567 | 17.395 | 23.119 | 2.233 | _ | 0     |
| 3.148 | 0     | 1.195  | 0     | 10.647 | 8.567  | 2.3   | _ | 0     |
| 4.086 | 0     | 0      | 0     | 7.038  | 8.843  | 0.719 | _ | 0     |
| 4.213 | 1.243 | 0      | 0     | 4.99   | 7.862  | 0     | _ | 0     |
| 5.053 | 0     | -0.024 | 0     | 1.357  | 8.095  | 0     |   | 0.952 |

As you can see, the data is somewhat non-sensical on first inspection. There are a lot of values and it's unclear what is important. Further, you can see that some hits are negative, which is a calibration artifact. We're looking for cerium hits, because we want to use the model to distinguish between engineered and natural cerium nano materials. As such, we're also suspicious of any particle with a low cerium response signal (RT 3.148-5.053).

  



### Data Utilities
Data utilities are found in the ```DataUtil.py``` - [here](https://github.com/eli-s-goldberg/Praetorius_Goldberg_2016/blob/master/src/nanogbcdt/DataUtil.py). 

For ease of use, utilities have been placed within a class. After the package has been imported (```from nanogbcdt.DataUtil import DataUtil```), the following methods are available. 