# **Starguard Methods**
##### `help()` 
> Print out all of the methods and its parameters. accept no parameter
<br><br>

##### `knnAlgorithmDetector(dataset_name.csv, image dir)`  
> receive 2 parameters. A dataset name in CSV format and an image directory. All parameters are required. It will return a prediction base on labels in the dataset. this method will expect that the label of the dataset is the last column of the dataset
<br><br>

##### `testDatasetAccuracy(dataset_name.csv)` print the accuracy of the dataset 
> Accept and only required one parameter. this will return an int or float value which is the score of the dataset in testing accuracy.
<br><br>

##### `showDataset(dataset_name.csv)` 
> Accept and require only one parameter. a CSV file. this method will print the dataset
<br><br>

##### `encodeHog(image dir)` 
> Accept and require only one parameter. A image. Rereturn a hog encoded image 
<br><br>

##### `toOneDimArray(multidimensional numpy array)` 
> Accept and require only one parameter, A NumPy array, Return a flattened version of the input array 
<br><br>

##### `createImageHogDataset(dataset_name.csv, image dir)` 
> Accept and require only two-parameter. A dataset in CSV format and an image. This method will create and save a dataset file in csv format
<br><br>


##### `addDataToImageHogDataset(dataset_name.csv, image dir, normal = bool)` 
> This method is used to add data to an existing dataset<br>
Accept 3 parameters and require only two-parameter. An existing dataset in CSV format, A image file. <br> 
the normal parameter is optional this parameter accepts a boolean a True and False value. if true the data that will be added will be classified as normal data or if its value is set to False the data will be classified as an anomaly. Default value is True.<br>
<br><br>

##### `createDatasetByCV(dataset_name.csv, add_data = bool, normal = bool)` 
> Accept 3 parameters all are required.<br>
This method is used to create a dataset using computer vision. This method will open 2 viewports for the camera. to close the viewport and exit the method. click the viewport and press the x button on your keyboard. If you want to save the current frame click the c on your keyboard to capture this will automatically stop the method when finish but you will  need to manually close both of the viewports
first is A dataset name must be formatted as CSV.<br>
add_data parameter accepts bool a True and False value. If set to True the method will expect an existing dataset and will be adding new data to it.
the normal parameter accepts a boolean value if set to True the data added will be classified as normal and anomaly if False. This will determine what is the classification of data that will be added
<br><br>

##### `anomalyDetectByHogImage(image_dir, dataset_name.csv)`
> Accept and require two parameters. <br>
print a prediction. to exit this method just click the camera viewport and click the x button on the keyboard <br>
image_dir parameter will accept an image file. 
dataset_name.csv parameter will accept an existing dataset file formatted as csv file
<br><br>

##### `anomalyDetectByCV(dataset_name.csv, cap_anomaly = bool, print_frame_class = bool, absolute_changes_detection = bool)` 
> print a prediction. this method will open the camera and will capture the image if the parameter is true. to exit this method just click the camera viewport and click the x button on the keyboard <br>
dataset_name.csv parameter will accept an existing dataset file formatted as csv file<br>
cap_anomaly parameter will accept boolean value a True and False value. When set to True the method will continuously print out the prediction on the terminal. Default is set to True.<br>
absolute_changes_detection parameter accepts boolean value a True and False value. When set to True the detector will detect every change in an individual pixel of the image. Default is False
<br><br>