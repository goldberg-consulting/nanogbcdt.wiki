The api is not super hard to use, but can be tricky. After you've successfully installed the model and tested it, feel free to browse the functions here to help you understand how the whole thing works. 

Jump to section: 
* [Prepping and cleaning the data](#prepping-and-cleaning-the-data)
  * [Visualizing and understanding the data](#visualizing-and-understanding-the-data)
    * [TOF data](#tof-data)
    * [TOF training data](#tof-training-data)
* [Data Utilities](#data-utilities)
  * [Method: ```filter_na```](#method-filter_na)
  * [Method: ```filter_negative```](#method-filter_negative)
  * [Method: ```apply_detection_threshold```](#method-apply_detection_threshold)
  * [Method: ```split_target_from_training_data```](#method-split_target_from_training_data)
  * [Method: ```conform_data_for_ml```](#method-conform_data_for_ml)
* [NatVsTech Methodsa](#natvstech-methods)
  * [Method: ```find_min_boosting_stages```](#method-find_min_boosting_stages)
  * [Method: ```find_optimum_gbc_parameters```](#method-find_optimum_gbc_parameters)
  * [Method: ```filter_noncritical_isotopes```](#method-filter_noncritical_isotopes)
  * [Method: ```apply_trained_classification```](#method-apply_trained_classification)
  * [Method: ```rfecv_feature_identify```](#method-rfecv_feature_identify)

***

# Prepping and cleaning the data

## Visualizing and understanding the data
[Time-of-flight (TOF)](http://www.tofwerk.com) mass analyzers are capable of recording the complete isotopic spectra during the detection of a single particle [TOF explanation]. As a result TOF data consists of a time (realtime or RT) and the isotope hits for each isotope. 

### TOF Data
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

### TOF training data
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

***
## Data Utilities
It's important to remove any artifacts or miscellaneous things from the data that may cause spurious training artifacts. These things need to be removed with an experts assistance _only_. The choice of filtering threshold and trigger isotope is important. Various data utilities were created to make this process easy. 

Data utilities are found in the ```DataUtil.py``` - [here](https://github.com/eli-s-goldberg/Praetorius_Goldberg_2016/blob/master/src/nanogbcdt/DataUtil.py). For ease of use, utilities have been placed within a class. After the package has been imported (```from nanogbcdt.DataUtil import DataUtil```), the following methods are available. 

### Method: ```filter_na```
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

### Method: ```filter_negative```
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

### Method: ```apply_detection_threshold ```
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

### Method: ```split_target_from_training_data```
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

### Method: ```conform_data_for_ml```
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

## NatVsTech Methods

### Method: ```find_min_boosting_stages```
```python
    def find_min_boosting_stages(self, training_df, target_df, gbc_base_params):
        """
        :param training_df: dataframe; dataframe containing isotope data
        :param target_df: dataframe; dataframe containing classification data
        :param gbc_base_params: dict; dict containing initial parameters for the gbc
        :return: integer; returns optimal number of boosting stages
        """
        def heldout_score(clf, X_test, y_test, max_n_estimators):
            """compute deviance scores on ``X_test`` and ``y_test``. """
            clf.fit(X_test, y_test)
            score = np.zeros((max_n_estimators,), dtype=np.float64)
            for i, y_pred in enumerate(clf.staged_decision_function(X_test)):
                score[i] = clf.loss_(y_test, y_pred)
            return score

        # conform src
        conformed_data = DataUtil.conform_data_for_ml(training_df=training_df, target_df=target_df)

        # determine minimum number of estimators with least overfitting
        gbc = GradientBoostingClassifier(**gbc_base_params)
        self.gbc_base = gbc

        x_range = np.arange(gbc_base_params['n_estimators'] + 1)
        test_score = heldout_score(gbc, conformed_data[0], conformed_data[1], gbc_base_params['n_estimators'])

        # min loss according to test (normalize such that first loss is 0)
        test_score -= test_score[0]
        test_best_iter = x_range[np.argmin(test_score)]
        self.optimum_boosting_stages = test_best_iter
        return self, test_best_iter
```

```gbc_base_params``` A dict containing the initial training parameters for the gradient boosting classifier. Pass a dict. A sample dict is provided below: 
``` python
GBC_INIT_PARAMS = {'loss': 'deviance', 'learning_rate': 0.1,
		   'min_samples_leaf': 100, 'n_estimators': 1000,
		   'max_depth': 5, 'random_state': None, 'max_features': 'sqrt'}
```
### Method: ```find_optimum_gbc_parameters```
```python 
    def find_optimum_gbc_parameters(self, crossfolds=5,
                                    training_df=[],
                                    target_df=[],
                                    gbc_search_params=[]):
        """
        :param crossfolds: int; number of crossfolds
        :param training_df: dataframe; dataframe containing isotope data
        :param target_df: dataframe; dataframe containing classification data
        :param gbc_search_params: dict; dict containing gbc search space 
        :return: dict; dict contains optimal parameters for gbc
        """

        grid_searcher = GridSearchCV(estimator=self.gbc_base,
                                     cv=crossfolds,
                                     param_grid=gbc_search_params,
                                     n_jobs=-1)

        # conform src
        (X, y) = DataUtil.conform_data_for_ml(training_df=training_df, target_df=target_df)

        # call the grid search fit using the src
        grid_searcher.fit(X, y)

        # store and print the best parameters
        gbc_best_params = grid_searcher.best_params_

        # re-initialize classifier with best params and fit
        if self.optimum_boosting_stages:
            gbc_best_params['n_estimators'] = self.optimum_boosting_stages

        gbc_fitted = GradientBoostingClassifier(**gbc_best_params)

        return gbc_fitted
```

### Method: ```filter_noncritical_isotopes```
```python 
    def filter_noncritical_isotopes(self, training_df, critical_isotopes):
        """
        :param training_df: dataframe; dataframe containing isotope data
        :param critical_isotopes: list; list of isotope names to remain
        :return: dataframe; dataframe containing only critical isotopes
        """
        # drop all but critical isotopes (occurs after critical isotopes are found)
        non_crit_isotopes = set(list(training_df)) - set(critical_isotopes)
        return training_df.drop(non_crit_isotopes, axis=1)

```

### Method: ```apply_trained_classification```
``` python 
    def apply_trained_classification(self,
                                     test_data_path='',
                                     output_summary_data_path='',
                                     output_summary_base_name='',
                                     gbc_fitted='gbc_fitted',
                                     track_class_probabilities=[0.1, 0.1],
                                     isotope_trigger='140Ce',
                                     training_df=pd.DataFrame,
                                     target_df=pd.DataFrame,
                                     filter_neg=True,
                                     apply_threshold=True,
                                     threshold_value = 0,
                                     critical_isotopes=False,  # provide an array
                                     track_particle_counts=True):
        """
        :param test_data_path: string; string test data path. Preferred to pass os.path() 
        :param output_summary_data_path: string
        :param output_summary_base_name: string
        :param gbc_fitted: scikit-learn abc object; 
        :param track_class_probabilities: 2-element array; [0.1,0.1] is remove values between 10-90% likelihood.  
        :param isotope_trigger: string; string containing isotope name
        :param training_df: dataframe
        :param target_df: dataframe
        :param filter_neg: boolean; True is filter negatives
        :param apply_threshold: boolean; True is apply threshold 
        :param threshold_value: float
        :param critical_isotopes: list; list of critical isotope names
        :param track_particle_counts: boolean; True means track class probability threshold
        :return: 
        """
        X_test_predicted_track = []
        X_test_predicted_proba_track = []
        X_test_data_track = pd.DataFrame()

        os.chdir(test_data_path)
        test_data_names = glob.glob('*.csv')

        (X, y) = DataUtil.conform_data_for_ml(training_df=training_df, target_df=target_df)

        gbc = gbc_fitted.fit(X, y)

        for test in test_data_names:

            # initialize a variable to track the csv src names
            run_name = str(test)

            # import in test src for particular run into dataframe.
            test_data = pd.read_csv(os.path.join(
                test_data_path, test), header=0, index_col=0)
            test_data.reset_index(drop=True, inplace=True)

            # filter negative, if assigned
            if filter_neg:
                test_data = DataUtil.filter_negative(data=test_data)

            # apply threshold, if assigned
            if apply_threshold:
                test_data = DataUtil.apply_detection_threshold(data=test_data, 
                                    isotope_trigger=isotope_trigger,
                                    threshold_value = threshold_value )

            # drop all but critical isotopes (occurs after critical isotopes are found)
            if critical_isotopes:
                non_crit_isotopes = set(list(training_df)) - set(test_data)
                test_data = test_data.drop(non_crit_isotopes, axis=1)

            # assign original src a new name for later analysis
            X_test_preserved = test_data.copy(deep=True)

            # change format for machine learning
            X_test = test_data.as_matrix()

            # use trained classifier to predict imported src
            X_test_predicted = gbc.predict(X_test)
            X_test_predicted_track.append(X_test_predicted)

            # use trained classifier to output trained probabilities
            X_test_predicted_proba = gbc.predict_proba(X_test)
            X_test_predicted_proba_track.append(X_test_predicted_proba)

            total_nat_above_proba_thresh = []
            total_tech_above_proba_thresh = []

            # determine the number of natural particles with prediction proba < 90%
            if track_class_probabilities:
                class_proba = X_test_predicted_proba
                print(np.where(class_proba[:, 0] <= 0.5))
                total_natural_by_proba = len(np.where(class_proba[:, 0] <= 0.5)[0])
                total_technical_by_proba = len(np.where(class_proba[:, 1] <= 0.5)[0])

                nat_above_thresh = len(np.where(class_proba[:, 0] <= track_class_probabilities[0])[0])
                tech_above_thresh = len(np.where(class_proba[:, 1] <= track_class_probabilities[1])[0])

                total_nat_above_proba_thresh = total_natural_by_proba - nat_above_thresh
                total_tech_above_proba_thresh = total_technical_by_proba - tech_above_thresh

            # keep track of particle counts in predictions
            if track_particle_counts:
                X_test_nat_count = list(X_test_predicted).count(1).__float__()
                X_test_tec_count = list(X_test_predicted).count(0).__float__()

                # Organize and track src for table
                X_test_data = pd.DataFrame()
                X_test_data['run_name'] = [run_name]
                X_test_data['total_particle_count'] = [
                    X_test_nat_count + X_test_tec_count]
                X_test_data['nat_particle_count'] = [X_test_nat_count]
                X_test_data['tec_particle_count'] = [X_test_tec_count]
                X_test_data['nat_above_proba_thresh'] = [total_nat_above_proba_thresh]
                X_test_data['tech_above_proba_thresh'] = [total_tech_above_proba_thresh]

                X_test_data_track = X_test_data_track.append(X_test_data)

                X_test_nat_proba = pd.DataFrame(X_test_predicted_proba)
                X_test_preserved['natural_class_proba'] = np.array(X_test_nat_proba[1])
                X_test_preserved.to_csv(os.path.join(output_summary_data_path,
                                                     'filtered_data', str('filtered_' + run_name[:-4] +
                                                                          output_summary_base_name)))

        X_test_data_track.to_csv(os.path.join(output_summary_data_path, 'data_summaries',
                                              output_summary_base_name), index=False)
        return X_test_data_track
```


### Method: ```rfecv_feature_identify```
``` python 
    def rfecv_feature_identify(self, training_df=[], target_df=[],
                           n_splits=30, test_size=0.15, random_state=0,
                           cv_grid_search=False,
                           gbc_init_params=[], kfolds=5, gbc_grid_params=[],
                           find_min_boosting_stages=False):
    """
    :param training_df: dataframe
    :param target_df: dataframe
    :param n_splits: integer
    :param test_size: float; value between 0 and 1
    :param random_state: float; 0 is random
    :param cv_grid_search: dict 
    :param gbc_init_params: dict
    :param kfolds: int
    :param gbc_grid_params: dict
    :param find_min_boosting_stages: boolean; True means find min boosting stages
    :return:
    """

    # containerize for speed
    result = RFECVResult()

    # Store the feature names by using the headers in the trainingData DataFrame.
    feature_names = list(training_df.columns.values)

    # conform src
    (X_all, y_all) = DataUtil.conform_data_for_ml(training_df=training_df, target_df=target_df)

    # initialize split cross validation
    sss = StratifiedShuffleSplit(n_splits=n_splits, test_size=test_size, random_state=random_state)

    # modify class function to enable gbc with rfecv
    class GradientBoostingClassifierrWithCoef(GradientBoostingClassifier):
        def fit(self, *args, **kwargs):
            super(GradientBoostingClassifierrWithCoef, self).fit(*args, **kwargs)
            self.coef_ = self.feature_importances_

    # initialize gbc with altered class definition
    gbc = GradientBoostingClassifierrWithCoef(**gbc_init_params)

    # loop through splits
    run = 0
    for train_index, test_index in sss.split(X=X_all, y=y_all):
        X_train, X_holdout = X_all[train_index], X_all[test_index]
        y_train, y_holdout = y_all[train_index], y_all[test_index]

        run += 1
        print('Runs: ', run, ' of ', n_splits)

        optimum_boosting_stages = 1
        if find_min_boosting_stages:
            optimum_boosting_stages = self.find_min_boosting_stages(gbc_base_params=gbc_init_params,
                                                                    training_df=training_df, target_df=target_df)[1]
            gbc_init_params['n_estimators'] = optimum_boosting_stages
            print('optimum_boosting_stages=', optimum_boosting_stages)

        if cv_grid_search:
            gbc_grid_fitted_params = self.find_optimum_gbc_parameters(crossfolds=5,
                                                                      training_df=training_df, target_df=target_df,
                                                                      gbc_search_params=gbc_grid_params)
            if find_min_boosting_stages:
                gbc_grid_fitted_params['n_estimators'] = optimum_boosting_stages

            # re-initialize GBC with grid-fit parameters
            gbc = GradientBoostingClassifierrWithCoef(**gbc_grid_fitted_params)

        # Define RFECV function, can  use 'accuracy' or 'f1' f1_weighted, f1_macro
        rfecv = RFECV(estimator=gbc, step=1, cv=kfolds, scoring='f1_weighted')  # , n_jobs=-1)

        # First, the recursive feature elimination model is trained. This fits to the optimum model and begins
        # recursion.
        rfecv = rfecv.fit(X_train, y_train)

        # Second, the cross-validation scores are calculated such that grid_scores_[i] corresponds to the CV score
        # of the i-th subset of features. In other words, from all the features to a single feature, the cross
        # validation score is recorded.
        result.grid_scores_ = result.grid_scores_.append([rfecv.grid_scores_])

        # Third, the .support_ attribute reports whether the feature remains after RFECV or not. The possible
        # parameters are inspected by their ranking. Low ranking features are removed.
        rfecv_support = rfecv.support_

        #  True/False values, where true is a parameter of importance identified by
        # recursive alg.

        # possible_params = rfecv.ranking_
        # min_feature_params = rfecv.get_params(deep=True)
        # optimum_lengths = optimum_lengths.append([rfecv.n_features_])
        feature_set_ids = list(rfecv_support)
        feature_set_ids = list(feature_set_ids)
        feature_names = list(feature_names)
        # named_features = list(training_df.columns.values)
        # named_features = np.array(named_features)

        # Loop over each item in the list of true/false values, if true, pull out the corresponding feature name
        # and store it in the appended namelist. This namelist is rewritten each time, but the information is
        # retained.
        name_list = []  # Initialize a blank array to accept the list of names for features identified as 'True',
        # or important.
        for i in range(0, len(feature_set_ids)):
            if feature_set_ids[i]:
                name_list.append(feature_names[i])

        result.name_list_ = result.name_list_.append([pd.DataFrame(name_list)])  # append the name list

        # Fourth, the training process begins anew, with the objective to trim to the optimum feature and retrain
        # the model without cross validation i.e., test the holdout set. The new training test set size for the
        # holdout validation should be the entire 90% of the training set (X_trimTrainSet). The holdout test
        # set also needs to be trimmed. The same transformation is performed on the holdout set (X_trimHoldoutSet).
        X_trim_training_set = rfecv.transform(X_train)
        X_trim_holdout_set = rfecv.transform(X_holdout)

        # Fifth, no recursive feature elimination is needed (it has already been done and the poor features
        # removed).
        # Here the model is trained against the trimmed training set X's and corresponding Y's.
        gbc.fit(X_trim_training_set, y_train)

        # Holdout test results are generated here.
        # Predict the class from the holdout dataset
        holdout_predictions = rfecv.predict(X_holdout)

        # determine the F1
        rfc_f1 = metrics.f1_score(y_holdout, holdout_predictions, pos_label=None, average='weighted')
        # determine the R^2 Score
        rfc_r2 = metrics.r2_score(y_holdout, holdout_predictions)
        # determine the MAE - Do this because we want to determine sign.
        rfc_mae = metrics.mean_absolute_error(y_holdout, holdout_predictions)

        # append the previous scores for aggregated analysis.
        result.class_scores_f1_ = result.class_scores_f1_.append([rfc_f1])
        result.class_scores_r2_ = result.class_scores_r2_.append([rfc_r2])
        result.class_scores_mae_ = result.class_scores_mae_.append([rfc_mae])

        # determine the feature importances for aggregated analysis.
        result.feature_importances_ = result.feature_importances_.append([gbc.feature_importances_])

    return result
```
Recursive feature elimination with cross validation (RFECV) is used to identify the optimum features for training.

```n_splits``` sets the number of shuffle split train/test indices to split data in train/test sets, which returns stratified randomized folds. Pass an int. 

```test_size``` represents the proportion of the dataset to include in the test split and should be between 0 and 1. Pass a float <1.

```random_state``` If 0, calls a pseudo-random number generator state used for random sampling. Pass int or 0 (random state)

```cv_grid_search``` If true, apply an additional step that optimizes training parameters for each model run by iteratively examining the provided grid search space. Pass True or False

```gbc_init_params``` Provide the initial training gbc parameters. If you want to use previously optimized parameters, pass the array of parameters found in ```find_optimum_gbc_parameters(**kwargs)```

```kfolds``` The number of cross validation folds. Pass an integer. 

```gbc_grid_params``` The provided grid search space of parameters. Pass a dict. This can look as follows for gradient boosting classification. For a complete list of tunable parameters, please visit [Scikit-learn GBC](http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html). 
  ``` python
  GBC_GRID_SEARCH_PARAMS = {'loss': ['exponential', 'deviance'],
			    'learning_rate': [0.01, 0.1],
			    'min_samples_leaf': [50, 100],
			    'random_state': [None],
			    'max_features': ['sqrt', 'log2'],
			    'max_depth': [5],
			    'n_estimators': [1000]}
  ```


```find_min_boosting_stages``` This will enable you to ignore the ```'n_estimators'``` in ```GBC_GRID_SEARCH_PARAMS``` and automatically use a loss function to find the optimal number of boosting stages. 