# How to create Dataset
Dataset will be the memory part in the brain of your model. The better dataset the better model.

### create dataset using the GUI

**Create dataset using cv2 function**<br>
![Guide image](https://github.com/callmemark/StarGuard/blob/main/wikiimages/Screenshot%20(14).png)<br>
Below the _Create or add data to dataset_ label are the parameters that is used to create a dataset<br>
1. First is the _new dataset name_. You need to add a name to your dataset and makesure that is its format is .csv
1. the _Existing file_ parameter will get a true and false value. this will determine if you are going to add data to the dataset.
If its set to true the program will expect a existing dataset. If you want to add data to a existing data set. set that value to true
1. the _classification_ parameter will determine if the data added is a anomaly or a normal image
1. If you are good with the parameters. Click the _Create Dataset_ to create or update the dataset. You can see the process by looking at the terminal.
