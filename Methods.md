# **Starguard Methods**
*  `stg.module.help()` Print out all of the methods and its parameters <br><br>
* `knnAlgorithmDetector(dataset name.csv, image dir)`  Return a prediction. type str <br><br>
* `testDatasetAccuracy(dataset name.csv)` print the accuracy of the dataset <br><br>
* `showDataset(dataset name.csv)` print the dataset <br><br>
* `encodeHog(image dir)` return a hod encoded image <br><br>
* `toOneDimArray(multidimensional numpy array)` return a flattened version of the input array <br><br>
* `createImageHogDataset(dataset name.csv, image dir)` create a dataset file <br><br>
* `addDataToImageHogDataset(dataset name.csv, image dir, bool)` add data to the existing dataset <br><br>
* `createDatasetByCV(dataset name.csv, add_data = bool, data_classification = "normal" or "anomaly str)` create or add new data to a dataset <br><br>
* `anomalyDetectByHogImage(image dir, dataset name.csv)` print a prediction. to exit this method just click the camera viewport and click the x button on keyboard <br><br>
* `anomalyDetectByCV(dataset name.csv, cap_anomaly = bool, print_frame_class = bool, absolute_changes_detection = bool)` print a prediction. this method will open the cameraand will capture the image if parameter is true. to exit this method just click the camera viewport and click the x button on keyboard <br><br>