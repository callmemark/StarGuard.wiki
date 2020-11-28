# How to create Dataset
Dataset will be the memory part in the brain of your model. The better dataset the better model.

### create a dataset using the GUI

**Create dataset using cv2 function**<br>
![Guide image](https://github.com/callmemark/StarGuard/blob/main/wikiimages/Screenshot%20(14).png)<br>
Below the _Create or add data to dataset_ label are the parameters that are used to create a dataset<br>
1. First is the _new dataset name_. You need to add a name to your dataset and make sure that is its format is .csv
1. the _Existing file_ parameter will get a true and false value. this will determine if you are going to add data to the dataset.
If it's set to true the program will expect an existing dataset. If you want to add data to an existing data set. set that value to true
1. the _classification_ parameter will determine if the data added is an anomaly or a normal image
1. If you are good with the parameters. Click the _Create Dataset_ to create or update the dataset. You can see the process by looking at the terminal.
1. Two viewports **MUST** open and you **must** be able to see the image through it. this will be your viewport to see if the image is in the frame. The big viewport is what the camera sees and the smaller viewport will be the final image that will be added to the dataset
1. To capture and save the current frame. Click one of the frames and click the letter **c** on your keyboard after that you must see the following in the terminal (Image below, disregard the error if a "new dataset added" message is seen). <br>
![Guide image](https://github.com/callmemark/StarGuard/blob/main/wikiimages/Screenshot%20(16).png)
1. check the directory where the program run and a CSV file must be created

**Same process on a single image detection but this time you will provide an image**
![Guide image](https://github.com/callmemark/StarGuard/blob/main/wikiimages/Screenshot%20(15).png)


<br><br>
### create dataset using the main module on terminal
> NOTE! you must have python installed directly into the machine to use python on your terminal or cmd
1. First open your terminal or cmd on windows.
1. In your terminal navigate to the folder where the program is downloaded
1. run python on your terminal 
1. import the main module with the code `import Starguard as stg`
1. after its imported use the code `stg.module.createDatasetByCV()` refer to the method guide for the parameters: https://github.com/callmemark/StarGuard/wiki/Methods#createdatasetbycvdataset_namecsv-add_data--bool-data_classification--normal-or-anomaly-str
1. Two viewports **MUST** open and you **must** be able to see the image through it. this will be your viewport to see if the image is in frame. The big viewport is what the camera sees and the smaller viewport will be the final image that will be added to the dataset
1. To capture and save the current frame. Click one of the frames and click the letter **c** on your keyboard after that you must see the following in the terminal (Image below, disregard the error if a "new dataset added" message is seen). <br>
![Guide image](https://github.com/callmemark/StarGuard/blob/main/wikiimages/Screenshot%20(25).png)
1. check the directory where the program run and a CSV file must be created