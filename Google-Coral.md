# Google Coral

You probably won't have to use this, but it's worth knowing. If the team advances to a point where a reliable neural network can be trained the Google Coral could be an excellent hardware option. The Coral line has a few products with dedicated TPUs (ML hardware) including the Dev Board, Dev Board Mini, and USB Accelerator. 

_Note_: FCPS has blocked Google Colab. Make sure to open Colab links in your personal account. 

_Note_: Get started by setting up the board [here](https://coral.ai/docs/dev-board/get-started). The documentation is pretty straightforward. I recommend using a Raspberry Pi to set up the Coral because it's infinitely easier with Linux. 

## Problem
Eventually, we want to detect red and green navigation buoys and adjust motor thrust and direction to go between those buoys. The first challenge is to actually detect the buoys using Google Coral. Coral is a super new product (“we used cutting edge machine learning hardware” for the resume) and therefore the documentation is a little tricky, with not much community support. 

The two main steps in the process are 1) building or finding a model and 2) running it on the Dev Board to get predictions. 

## Building or Finding a Model
Our problem is an object detection problem: from a video frame, we want to pick out the buoys and classify them as such. The Coral documentation suggests two models for this: MobileNet SSD and EfficientDet Lite. I think the EffecientDet model is slightly newer, but MobileNet SSD is pretty standard. In either case, Erika and I discovered that the standard COCO 90-object detection set does not recognize buoys, so we will have to train our own model. Fortunately for us, Google does provide retraining walkthroughs (found [here](https://colab.research.google.com/github/google-coral/tutorials/blob/master/retrain_detection_qat_tf1.ipynb) and [here](https://colab.research.google.com/github/google-coral/tutorials/blob/master/retrain_efficientdet_model_maker_tf2.ipynb)). I haven’t gone fully through either, but it looks relatively straightforward and brings us to an EdgeTPU compiled model ready for inferencing (more on that later). The challenge with this approach is the lack of training data available. 

_Note_: If you want to juice that sweet $150 Google silicon, try running Colab notebooks on the Dev Board (tutorial [here](https://colab.research.google.com/github/google-coral/tutorials/blob/master/run_colab_on_devboard.ipynb#scrollTo=zk7ekSr7UYuP)).

Alternatively, YOLO is another solid choice for object detection, and should ultimately be comparable to EfficientDet and MobileNet. There are tutorials online for training the YOLO model and it should be saved as a model.tflite with the labels.txt file. 

_Note_: We've included what little training data we have in the repo. 

Once we have a tflite model, the final step before actually using it is compiling it for the EdgeTPU. Google has a neat notebook for the trick here (note that this won’t run on the Dev Board; it has to use virtual resources). The command is `edgetpu_compiler [model]`, and it saves the compiled model as `model_edgetpu.tflite`. I think that’s the last step before going and running the model.

## Running the Model
I don’t have a very good idea how to do this and it’s concerning, but here’s a summary of the pieces I’ve managed to piece together.

###Way #1 - edgetpu_detect
The documentation gives the example:\
`edgetpu_detect --model ${DEMO_FILES}/ssd_mobilenet_v2_face_quant_postprocess_edgetpu.tflite`

My guess is that you could use `edgetpu_detect --model --labels` and get some good results, but I haven’t tested it.

However, it appears that the more comprehensive way to run a model is through a python script. This leads to:
###Way #2 - openCV
Github repo for opencv [here](google-coral/examples-camera/opencv). Open up detect.py for the relevant code. To run the model, call `python3 detect.py --model --labels`.

Lines 40-53 (set of lines starting with parser) take the arguments for --model and --labels as input for the script. This is where we get the option to use different models (compiled for edgetpu, model_edgetpu.tflite). 

Lines 56-59 do the heavy lifting of setting up the inferencing.

Line 61 opens up the camera with openCV, allowing openCV to take over for the video feed related stuff (as opposed to detection). 

The rest of the lines snag a frame using openCV, then use the pycoral API and the model to get the objects. openCV then draws boxes around the detected objects and shows it as a frame. 

The seduction of using openCV as a mediator is its simplicity and familiarity to people who have taken the CV course (maybe, I hear one class just drew squares).

Tensorflow has a similar example [here](https://github.com/tensorflow/examples/blob/master/lite/examples/object_detection/raspberry_pi/detect.py) that doesn’t use the Coral, but uses openCV on a Raspberry Pi. Just fun for comparison. 

## Inferencing
Inference is running a tflite model on the hardware to make predictions. In other words, after we train the model and freeze it, inferencing uses that model to do detection/classification. 

Inference has 4 main steps: Loading the model, transforming data to fit the model (resizing a frame, in our case), running inference, and interpreting the output (like drawing boxes).

TensorFlow provides a way to do this (shown [here](https://www.tensorflow.org/lite/guide/inference)), but the friendly folks at Google have written the lovely pycoral API to simplify the process. The Coral documentation walks us through a basic inference example [here](https://coral.ai/docs/edgetpu/tflite-python/#inferencing-example).
After importing needed pycoral and utility modules and parsing the model and labels input, we:
1. Initialize the interpreter. The interpreter takes care of inferencing.
```interpreter = edgetpu.make_interpreter(model_file)
interpreter.allocate_tensors()
```

2. We resize the image/frame/input for the interpreter.

3. Run inference: give an input and invoke (run) the interpreter. There are two ways to do this: 
We can use `pycoral.adapters.common` to set the input and then directly call `invoke()` on the interpreter:
```common.set_input(interpreter, image)
interpreter.invoke()
```

4. We can call `pycoral.util.run_inference(interpreter, input)` to combine the input and invoke call.
Get the output using one of the pycoral.adapter functions, like `pycoral.adapter.detect.get_objects()`. The pycoral.adapter module provides a really neat way to interface with certain model types; read more here.

I personally am not a fan of the VIM editor available on the Coral via the terminal, so we can write python in an IED and put it on the Coral using mdt push.
