# **Starguard Methods**
##### `help()` 
> Print out all of the methods and its parameters. accept no parameter
<br><br>

##### `knnAlgorithmDetector(dataset_name.csv, image dir)`  
> receive 2 parameter. A dataset name in csv format and an image directory. All parameters are required. It will return a prediction base on labels in the dataset. this method will expect that the label of the dataset is the last column of the dataset
<br><br>

##### `testDatasetAccuracy(dataset_name.csv)` print the accuracy of the dataset 
> Accept and only required one parameter. this will return a int or float value which is the score of the dataset in testing accuracy.
<br><br>

##### `showDataset(dataset_name.csv)` 
> Accept and require only one parameter. a csv file. this method will print the dataset
<br><br>

##### `encodeHog(image dir)` 
> Accept and require only one parameter. A image. Rereturn a hog encoded image 
<br><br>

##### `toOneDimArray(multidimensional numpy array)` 
> Accept and require only one parameter, A numpy array, Return a flattened version of the input array 
<br><br>

##### `createImageHogDataset(dataset_name.csv, image dir)` 
> Accept and require only two parameter. A dataset in csv format and an image. This method will create and save a dataset file in csv format
<br><br>


##### `addDataToImageHogDataset(dataset_name.csv, image dir, normal = bool)` 
> This method are use to add data to an existing dataset<br>
Accept 3 parameter and require only two parameter. A existing datset in csv format, A image file. <br> 
normal parameter is optional this parameter accept a boolean a True and False value. if true the data that will be added will be classified as normal data or if its value is set to False the data will be classify as anomaly. Default value is True.<br>
<br><br>

##### `createDatasetByCV(dataset_name.csv, add_data = bool, data_classification = "normal" or "anomaly str)` 
> Accept 3 parameters all are required.<br>
This method is use to create a dataset using computer vision. This method will open 2 viewport for the camera. to close the viewport and exit the method. click the viewport and press the x button on your keyboard. If you want to save the current frame click the c on your keyboard to capture this will auomatically stop the method when finish but you will  need to manually close both of the viewport
first is A dataset name must be formatted as csv.<br>
add_data parameter accept bool a True and False value. If set to True the method will expect a existing dataset and will be add new data to it.
data_classification parameter accept a string value of "normal" or "anomaly". This will determine what is the classification of data that will be added
<br><br>

##### `anomalyDetectByHogImage(image_dir, dataset_name.csv)`
> Accept and require two parameter. <br>
print a prediction. to exit this method just click the camera viewport and click the x button on keyboard <br>
image_dir parameter will accept image file. 
dataset_name.csv parameter will accept an existing dataset file formatted as csv file
<br><br>

##### `anomalyDetectByCV(dataset_name.csv, cap_anomaly = bool, print_frame_class = bool, absolute_changes_detection = bool)` 
> print a prediction. this method will open the camera and will capture the image if parameter is true. to exit this method just click the camera viewport and click the x button on keyboard <br>
dataset_name.csv parameter will accept an existing dataset file formatted as csv file<br>
cap_anomaly parameter will accept boolean value a True and False value. When set to True the method will continuously print out the prediction on the terminal. Default is set to True.<br>
absolute_changes_detection parameter accept boolean value a True and False value. When set to True the detector will detect every changes in individual pixel of the image. Default is False
<br><br>