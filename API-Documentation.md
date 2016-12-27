# API Documentation
The api is not super hard to use, but can be tricky. After you've successfully installed the model and tested it, feel free to browse the functions here to help you understand how the whole thing works. 

Jump to section: 
* [Prepping and cleaning the data](#prepping-and-cleaning-the-data)
  * [Visualizing and understanding the data](#visualizing-and-understanding-the-data)
    * [TOF data](#tof-data)
    * [TOF training data](#tof-training-data)
* [Cleaning the data](#cleaning-the-data)
  * [Data Utilities](#data-utilities)
    * [Method: ```filter_na```](#method-filter_na)
    * [Method: ```filter_negative```](#method-filter_negative)
    * [Method: ```apply_detection_threshold```](#method-apply_detection_threshold)
    * [Method: ```split_target_from_training_data```](#method-split_target_from_training_data)
    * [Method: ```conform_data_for_ml```](#method-conform_data_for_ml)

## Prepping and cleaning the data

### Visualizing and understanding the data
[Time-of-flight (TOF)](http://www.tofwerk.com) mass analyzers are capable of recording the complete isotopic spectra during the detection of a single particle [TOF explanation]. As a result TOF data consists of a time (realtime or RT) and the isotope hits for each isotope. 

#### TOF Data
Great question. Let's look. A selection of elements are shown in the table below from a sample taken from an unknown location (i.e., not a purely natural or engineered).  

Table 1: Abbreviated single-particle isotopic trace.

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

#### TOF training data
To train the classifier to distinguish between engineered and natural nano materials, we need to first show it what engineered and technical particles look like. In a very simplified explanation, as best as can be controlled, the natural training data is derived from a source with no known contamination of engineered cerium nano materials. 

Table 2: Abbreviated natural-onlysingle-particle isotopic trace.

| index | 25Mg   | 55Mn   | 59Co   | 139La   | 140Ce   | 141Pr  | _ | 238U   |
|-------|--------|--------|--------|---------|---------|--------|---|--------|
| 1     | 2.6333 | 0      | 0      | 10.2713 | 25.814  | 2.0285 | _ | 0      |
| 2     | 1.5857 | 1.3047 | 0      | 4.4571  | 6.1618  | 0.4    | _ | 0.0095 |
| 3     | 0      | 0      | 0      | 4.6571  | 14.3189 | 2.0143 | _ | 0.2143 |
| 4     | 5.3095 | 1.2286 | 0.8476 | 2.8143  | 19.4236 | 4.738  | _ | 0      |
| 5     | 0      | 1.2428 | 0      | 3.1571  | 7.4332  | 0      | _ | 0      |
| 6     | 1.6476 | 0      | 0.2762 | 7.638   | 6.6618  | 3.2333 | _ | 1.619  |
| 7     | 0.8905 | 2.7476 | 0      | 0.5762  | 125.97  | 0      | _ | 0      |
| 8     | 0      | 1.9809 | 0      | 15.6284 | 16.1141 | 2.019  | _ | 0.6905 |


The engineered training data is derived by artificially spiking a solution with technical cerium nano materials . The method is described in detail in the publication. 

Table 3: Abbreviated technical-only single-particle isotopic trace.

| index | 25Mg  | 55Mn  | 59Co  | 139La | 140Ce    | 141Pr | _ | 238U  |
|-------|-------|-------|-------|-------|----------|-------|---|-------|
| 1     | 0.357 | 0     | 0     | 0     | 432.628  | 0.719 | _ | 0     |
| 2     | 0     | 0     | 0.01  | 0     | 1217.367 | 2.052 | _ | 0     |
| 3     | 0     | 1.367 | 0     | 0     | 855.747  | 2.033 | _ | 1.786 |
| 4     | 0     | 0     | 0.657 | 1.829 | 742.554  | 0     | _ | 0     |
| 5     | 0     | 0     | 0     | 0     | 323.087  | 0     | _ | 0.738 |
| 6     | 0     | 0     | 2.976 | 0.976 | 481.185  | 1.271 | _ | 0.419 |
| 7     | 0     | 0.814 | 0     | 0     | 420.567  | 1.133 | _ | 0     |
| 8     | 0     | 0     | 0     | 0     | 1466.402 | 1.419 | _ | 0     |

### Cleaning the data
It's important to remove any artifacts or miscellaneous things from the data that may cause spurious training artifacts. These things need to be removed with an experts assistance _only_. The choice of filtering threshold and trigger isotope is important. Various data utilities were created to make this process easy. 

#### Data Utilities
Data utilities are found in the ```DataUtil.py``` - [here](https://github.com/eli-s-goldberg/Praetorius_Goldberg_2016/blob/master/src/nanogbcdt/DataUtil.py). For ease of use, utilities have been placed within a class. After the package has been imported (```from nanogbcdt.DataUtil import DataUtil```), the following methods are available. 

##### Method: ```filter_na```
``` python 
    """      
    :param data: dataframe  
    :return: dataframe
    """
    def filter_na(data):
        data = data.dropna()
        return data
```
This method can be called to filter a data frame to remove all rows that contain a column with an n/a value. Supervised machine learning requires that all data employed for training and testing have the same features (i.e., isotopes). This removes all data that doesn't conform to this criteria. 

##### Method: ```filter_negative```
```python 
    """      
    :param data: dataframe  
    :return: dataframe
    """
    def filter_negative(data):
        data = data[data >= 0].dropna()
        return data

```
This method can be called to filter a data frame to remove all rows that contain a column with an negative value. At this time it is the authors opinion that negative TOF isotope values should always be removed from training/classification. 

##### Method: ```apply_detection_threshold ```
``` python 
    """      
    :param data: dataframe  
    :param isotope_trigger: string; isotope name
    :param threshold_value: float; isotope hit value  
    :return: dataframe
    """
    def apply_detection_threshold(data, isotope_trigger='140Ce', threshold_value=0):
        data = data[data[isotope_trigger] >= threshold_value].dropna()
        return data
```
This method can be called to filter a data frame to remove all rows that contain a value within the ```isotope_trigger``` column below that established by the ```threshold_value```. 

##### Method: ```split_target_from_training_data```
``` python
    def split_target_from_training_data(df, target_name='classification'):
        """
        :param df: dataframe; dataframe containing isotope data and column for classification
        :param target_name: string; name of the target data column
        :return: training_df, target_df; training dataframe, target dataframe 
        """
        target_df = df[target_name]
        training_df = df.drop(target_name, axis=1)
        return training_df, target_df
```
In typical fashion, natural and technical training data are first appended with a classification column (e.g., 0 for technical) separately, and then concatenated _en masse_ to form the training database. The training data (isotope hits) must then be split from the target data (classification) for further processing. This method provides a convenient way to create the required data frames. 

##### Method: ```conform_data_for_ml```
``` python
    """
    :param training_df: dataframe; dataframe containing only training data
    :param target_df: dataframe; dataframe containing only target data
    :return: x, y; training data matrix; target data array
    """
    def conform_data_for_ml(training_df, target_df):
        x = training_df.as_matrix()
        y = np.array(target_df)
        return x, y
```
Training data must be in matrix form to be ingested; target data must be in an array to be ingested. The length of the matrix must be that of the array (i.e., there must be a row in the training data for every value in the array). 