### Description
DNN API for object detection was released on June 15, 2017 in tensorflow/models [repository](https://github.com/tensorflow/models), and soon was added to ck-tensorflow. It allows to train and validate your models easily and configure them in quite flexible way. More opportunities and details you may get in according [README](https://github.com/tensorflow/models/tree/master/research/object_detection)
### Dependencies
Tensorflow Object Detection API depends on the following libraries:
* Protobuf 2.6
* Pillow 1.0
* lxml
* Matplotlib
All these dependencies could be installed with pip. 

If you have some troubles with these libraries, visit [this page](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md) for more detailed information (**Dependencies** block only).

Also you need specific CuDNN library. On 11 october, 2017 it is 5.1 version (with 8.0 Cuda Toolkit)
### Installation via ck
The list of preconfigured models in ck is the following (names of according ck packages):
* tensorflowapimodel-ssd-inception-v2-pets
* tensorflowapimodel-faster-rcnn-resnet101-coco
* tensorflowapimodel-faster-rcnn-resnet101-voc
* tensorflowapimodel-faster-rcnn-resnet101-pets
* tensorflowapimodel-ssd-mobilenet-v1-pets
* tensorflowapimodel-ssd-mobilenet-v1-coco

The most actual list you may get manually with running:

```
ck list package:tensorflowapimodel*
```

Any model could be installed with:

```
ck install ck-tensorflow:package:{model_package_name}
```

### Running models

To work with them simply run tensorflow-api program and choose preferred model. It could be run before installation and all dependencies install automatically (also you can choose one model to install from the list above).

``` 
ck run ck-tensorflow:program:tensorflow-api
```


There is another way to work with your model - `module:model.tensorflowapi`. Its usage will be shown in the next block. Firstly you should get your model uid (read next block). Then you can train, retrain and validate your model with:
```
ck train model.tensorflowapi --model_uid={model_uid}
ck train model.tensorflowapi --model_uid={model_uid} --retrain
ck eval model.tensorflowapi --model_uid={model_uid}
```


### Configuring models

All models have their own configuration file. You may find your model in CK-TOOLS folder; configuration file is stored in model/ subfolder. 

Information about its location and name is also stored in env.sh file of the model. To get it run the following:
```
ck show env
```

With this command receive a list of all installed packages on your machine, find necessary model ENV uid  (first column). Then find env.sh file. `ck find repo:local` gives you folder where all env files are stored. Proceed there and then run `cat env/{env_uid}/env.sh`. `$CK_ENV_MODEL_TENSORFLOW_API_MODE + CK_ENV_MODEL_TENSORFLOW_API_PIPELINE_NAME$` gives you full path to configuration file of your model.

About structure and usage of config file you may read in [official guides](https://github.com/tensorflow/models/tree/master/research/object_detection/g3doc)
