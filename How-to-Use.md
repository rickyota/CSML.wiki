## Contents
- [Images](https://github.com/RickyOta/CSML/wiki/How-to-Use#images)
- [CSML Application](https://github.com/RickyOta/CSML/wiki/How-to-Use#csml-application)
- [CSML Codes](https://github.com/RickyOta/CSML/wiki/How-to-Use#csml-codes)

## Images
You have to prepare 3 kinds of images, training images, labeled images and inference images. Training Images and Labeled images are used to optimize classifier. Segmented Images of inference images are returned.  
Format of Images can be a folder containing images, one tiff file or one other image file.  Just Drag & Drop them when you use application. When you use codes, just put them into ```CSML/data/``` and specify in ```~.ini``` file. Format of returned images is png files for folder input or tiff file for tiff input.

### Training Images
Training images should be fluorescent images of embryos and corresponding to labeled images.  
The images can be color images or grayscale images. Refer example to ```CSML/data/folder_train/example_train.png```.


<img src="https://github.com/RickyOta/CSML/wiki/Images/example_train.png" width="256px">

### Labeled Images
Labeled images should be contoured binary images of training images. Only completely surrounded regions are used.  
The images should be binary images. Refer example to ```CSML/data/folder_label/example_label.png```.

<img src="https://github.com/RickyOta/CSML/wiki/Images/example_label.png" width="256px">

### Inference Images
Inference images should be fluorescent images of embryos like training images. Inference Images whose segmented images you want are set.
The images can be color images or grayscale images. Refer example to ```CSML/data/folder_label/example_infer.png```.

<img src="https://github.com/RickyOta/CSML/wiki/Images/example_infer.png" width="256px">

## CSML Application

### Installation
Download from [Releases](https://github.com/RickyOta/CSML/releases).

### Usage
1. Launch CSML.exe.
1. Train model (only for the first time).
	1. Drag & Drop the images file and the corresponding binary images file.  
	1. Specify name of model.
	1. Adjust the parameters if you want.
	1. Press "Start Training" button.
1. Infer images.
	1. Drag & Drop the images file which you want to segment. 
	1. Select the model which you want to use.
	1. Adjust the parameters if you want.
	1. Select output folder.
	1. Press "Start Infering" button.
1. Get segmented images file in output folder.

### Notes

- Click "Run with Example" to use examples.
- Format of Images can be a folder containing images, one tiff file or one other image file.  
- Accuracy displayed in model list is dot accuracy.

## CSML Codes
Please refer to this section if you want to run the codes directly.

### Requirement
- Python >=3.6
- Chainer >=3.2
- OpenCV >=3.4

### Installation
Download CSML codes directly from github.
```
git clone https://github.com/RickyOta/CSML.git
```

### Usage
#### Training Classifier and Inferring Images
If you have no trained classifiers, you have to train classifier first.  

1. Add training, labeled and inference images to ```CSML/data/```.  
    The format can be a folder containing images, one tiff file or one other image file.  
1. Edit values in ```CSML/train_infer_example.ini```.  
	You can edit ini file name as long as it starts with 'train_infer'.  
1. Execute
	```
	python src/main.py train_infer_example.ini
	```
1. Inferred images are saved in ```CSML/result/```.  

#### Only Inferring Images
If you have trained classifier, you can only infer images.  

1. Add training, labeled and inference images to ```CSML/data/```.  
    The format can be a folder containing images, one tiff file or one other image file.  
1. in ```CSML/infer_example.ini``` for only inference.  
    You can edit ini file name as long as it starts with 'infer'.  
1. Execute
	```
	python src/main.py infer_example.ini
	```
1. Inferred images are saved in ```CSML/result/```.
