---
layout: post
title: "Investigate AWS tensorflow neuron SDK"
permalink: /_posts/AWSNeuronSDK
---

- Setup an AWS Inf1.2xlarge/Inf1.xlarge instance ubuntu 20

- Install packages on that instance

```bash
# in the home folder
sudo apt-get update
. /etc/os-release
sudo tee /etc/apt/sources.list.d/neuron.list > /dev/null <<EOF
deb https://apt.repos.neuron.amazonaws.com ${VERSION_CODENAME} main
EOF
wget -qO - https://apt.repos.neuron.amazonaws.com/GPG-PUB-KEY-AMAZON-AWS-NEURON.PUB | sudo apt-key add -
sudo systemctl stop neuron-rtd
sudo apt-get install linux-headers-$(uname -r) -y
sudo apt-get install aws-neuronx-dkms -y
sudo apt-get install aws-neuronx-tools -y
export PATH=/opt/aws/neuron/bin:$PATH
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install python3.7
sudo apt-get install -y python3.7-venv g++
python3.7 -m venv ~/aws_neuron_tensorflow2.5.3_p37
source ~/aws_neuron_tensorflow2.5.3_p37/bin/activate
pip install -U pip
pip config set global.extra-index-url https://pip.repos.neuron.amazonaws.com
pip install tensorflow-neuron==2.5.3.* neuron-cc "protobuf"
pip install neuronperf
pip install pillow
```

- Upload tensorflow frozen graph .pb file to instance

- Run this compile.py script to compile tensorflow .pb file to neuron model


```python
import argparse
import numpy as np
#import tensorflow as tf
import tensorflow.compat.v1 as tf
tf.disable_v2_behavior()
import tensorflow.neuron as tfn
import shutil
from tensorflow.python.saved_model import signature_constants
from tensorflow.python.saved_model import tag_constants
import os
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--input_node_name", type=str, default="image", help="Name of input node name. Separate by , ")
parser.add_argument("--output_node_name", type=str, default="", help="Name of output node name. Separate by ,")
parser.add_argument("--output_path", type=str, default="/data", help="Path for storing compiled AWS tensorflow neuron model")
args = parser.parse_args()
input_node_names = args.input_node_name.split(",")
output_node_names = args.output_node_name.split(",")
# Save frozen graph to saved model
saved_model_dir = './frozen_graph_saved_model'
if os.path.exists(saved_model_dir):
  shutil.rmtree(saved_model_dir)
builder = tf.saved_model.builder.SavedModelBuilder(saved_model_dir)
with tf.gfile.GFile(args.frozen_pb, "rb") as f:
    graph_def = tf.GraphDef()
    graph_def.ParseFromString(f.read())
sigs = {}
input_tensor_shape = (1, 192, 192, 3)
np.random.seed(0)
with tf.Session(graph=tf.Graph()) as sess:
    # name="" is important to ensure we don't get spurious prefixing
    tf.import_graph_def(graph_def, name="")
    g = tf.get_default_graph()
    inputs = {}
    outputs = {}
    feed_dict = {}
    for one_input in input_node_names:
        input_tensor = g.get_tensor_by_name(f'{one_input}:0')
        inputs[one_input] = input_tensor
        intput_tensor_shape = input_tensor.shape
        print(f'intput_tensor_shape {intput_tensor_shape}')
        feed_dict = {one_input: np.random.rand(1, intput_tensor_shape[1], intput_tensor_shape[2], intput_tensor_shape[3])}
    for one_output in output_node_names:
        output_tensor = g.get_tensor_by_name(f'{one_output}:0')
        outputs[one_output] = output_tensor
    sigs[signature_constants.DEFAULT_SERVING_SIGNATURE_DEF_KEY] = \
        tf.saved_model.signature_def_utils.predict_signature_def(
            inputs, outputs)
    builder.add_meta_graph_and_variables(sess,
                                        [tag_constants.SERVING],
                                        signature_def_map=sigs)
builder.save()
tfn.saved_model.compile(saved_model_dir, args.output_path, model_feed_dict=feed_dict)
```

```bash
python compile.py --frozen_pb ./SOURCE_MODEL.pb --input_node_name='image' --output_node_name='Identity' --output_path ./SOURCE_MODEL_neuron
```

The optimized model is saved at ./SOURCE_MODEL_neuron


- Run this script benchmark.py to collect average inference time


```python
import os
# Set Environment
os.environ['NEURON_RT_NUM_CORES']='1'
import tensorflow as tf
import neuronperf as npf
import neuronperf.tensorflow  # or tensorflow, mxnet
import numpy as np
import argparse
import os
import tensorflow.neuron as tfn
from concurrent import futures
import time
from PIL import Image
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--test_image", type=str, default="./image-00001.jpg", help="input test image")
args = parser.parse_args()
# # Test running on an input image 
img = tf.keras.preprocessing.image.load_img(args.test_image)
input_image = tf.keras.preprocessing.image.img_to_array(img)
input_image = np.reshape(input_image, [1, 192, 192, 3])
with tf.compat.v1.Session(graph=tf.Graph()) as sess:                                            
  meta_graph = tf.compat.v1.saved_model.loader.load(sess, ["serve"], args.frozen_pb)
  sig_def = meta_graph.signature_def[tf.saved_model.DEFAULT_SERVING_SIGNATURE_DEF_KEY]
  print(sig_def)
  start_time = time.time()
  iter_num = 100
  for i in range(iter_num):
    y_pred = sess.run('StatefulPartitionedCall:0', feed_dict={'serving_default_image:0': input_image})
    #y_pred = sess.run('Identity:0', feed_dict={'image:0': input_image})       
  end_time = time.time()
  elapsed_time = end_time - start_time
  print(f'Avg inference time: {elapsed_time * 1000 / iter_num} ms')
  print(y_pred)
  out_tensor = y_pred
  for _ in range(out_tensor.shape[3]) :
      float_array_2d = out_tensor[0, :, :, _]
      uint8_array = (float_array_2d * 255).astype(np.uint8)
      img = Image.fromarray(uint8_array)
      img.save("heatmap%s.png"%_)
```
```bash
python benchmark.py --frozen_pb ./SOURCE_MODEL_neuron --test_image ./image-00002.png
```

We get output:

```
Inf1.xlarge instance:
Neuron model: Avg inference time: 12.63 ms
Inf1.2xlarge instance:
Neuron model: Avg inference time: 12.57 ms
```

We can run this script benchmark_tf.py to collect original tensorflow model running time

```python
import os
# Set Environment
os.environ['NEURON_RT_NUM_CORES']='1'
import tensorflow as tf
import neuronperf as npf
import neuronperf.tensorflow  # or tensorflow, mxnet
import numpy as np
import argparse
import os
import tensorflow.neuron as tfn
from concurrent import futures
import time
from PIL import Image
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--test_image", type=str, default="./image-00001.jpg", help="input test image")
args = parser.parse_args()
# # Test running on an input image 
img = tf.keras.preprocessing.image.load_img(args.test_image)
input_image = tf.keras.preprocessing.image.img_to_array(img)
input_image = np.reshape(input_image, [1, 192, 192, 3])
with tf.compat.v1.Session(graph=tf.Graph()) as sess:                                            
  meta_graph = tf.compat.v1.saved_model.loader.load(sess, ["serve"], args.frozen_pb)
  sig_def = meta_graph.signature_def[tf.saved_model.DEFAULT_SERVING_SIGNATURE_DEF_KEY]
  print(sig_def)
  start_time = time.time()
  iter_num = 100
  for i in range(iter_num):
    y_pred = sess.run('Identity:0', feed_dict={'image:0': input_image})       
  end_time = time.time()
  elapsed_time = end_time - start_time
  print(f'Avg inference time: {elapsed_time * 1000 / iter_num} ms')
  print(y_pred)
  out_tensor = y_pred
  for _ in range(out_tensor.shape[3]) :
      float_array_2d = out_tensor[0, :, :, _]
      uint8_array = (float_array_2d * 255).astype(np.uint8)
      img = Image.fromarray(uint8_array)
      img.save("heatmap%s.png"%_)

```
```bash
python benchmark_tf.py --frozen_pb ./frozen_graph_saved_model/ --test_image ./image-00002.png 
```
Get data


```
Inf1.xlarge instance:
Original Tensorflow model: Avg inference time: 28.92 ms
Inf1.2xlarge instance:
Neuron model: Avg inference time: 12.57 ms
```

We can run this benchmark_tflite.py script to collect tflite model running time


```python
import os
# Set Environment
os.environ['NEURON_RT_NUM_CORES']='1'
import tensorflow as tf
import neuronperf as npf
import neuronperf.tensorflow  # or tensorflow, mxnet
import numpy as np
import argparse
import os
import tensorflow.neuron as tfn
from concurrent import futures
import time
from PIL import Image
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--test_image", type=str, default="./image-00001.jpg", help="input test image")
args = parser.parse_args()
# # Test running on an input image 
img = tf.keras.preprocessing.image.load_img(args.test_image)
input_image = tf.keras.preprocessing.image.img_to_array(img)
input_image = np.reshape(input_image, [1, 192, 192, 3])
# Test run tflite model
interpreter = tf.lite.Interpreter(model_path=args.frozen_pb, num_threads=1)
interpreter.allocate_tensors()
# Get input and output tensors.
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()
interpreter.set_tensor(input_details[0]['index'], input_image)
start_time = time.time()
iter_num = 100
for i in range(iter_num):
  interpreter.invoke()
  output_data = interpreter.get_tensor(output_details[0]['index'])
end_time = time.time()
elapsed_time = end_time - start_time
print(f'Avg inference time: {elapsed_time * 1000 / iter_num} ms')
```
```bash
python benchmark_tflite.py --frozen_pb ./SOURCE_MODEL.tflite --test_image ./image-00002.png 
```
We can modify the num_threads argument in tf.lite.Interpreter

Get data


```
Instance: Inf1.xlarge
tflite 1  thread : Avg inference time: 35.85 ms
tflite 2  threads: Avg inference time: 24.68 ms
tflite 4  threads: Avg inference time: 26.12 ms
tflite 8  threads: Avg inference time: 27.91 ms
tflite 16 threads: Avg inference time: 30.58 ms
Instance: Inf1.2xlarge
tflite 1  thread : Avg inference time: 26.88 ms
tflite 2  threads: Avg inference time: 22.55 ms
tflite 4  threads: Avg inference time: 19.14 ms
tflite 8  threads: Avg inference time: 19.24 ms
tflite 16 threads: Avg inference time: 20.80 ms
```

### Update to test on Inf2 instance
- start Inf2.xlarge EC2 instance

- setup the instance 


```bash
# Install Python venv 
sudo apt-get install -y python3.8-venv g++ 
# Create Python venv
python3.8 -m venv aws_neuron_venv_tensorflow_inf2
# Activate Python venv 
source aws_neuron_venv_tensorflow_inf2/bin/activate 
python -m pip install -U pip 
# Install Jupyter notebook kernel
pip install ipykernel 
python3.8 -m ipykernel install --user --name aws_neuron_venv_tensorflow --display-name "Python (tensorflow-neuronx)"
pip install jupyter notebook
pip install environment_kernels
# Set pip repository pointing to the Neuron repository 
python -m pip config set global.extra-index-url https://pip.repos.neuron.amazonaws.com
# Install wget, awscli 
python -m pip install wget 
python -m pip install awscli 
# Install Neuron Compiler and Framework
python -m pip install neuronx-cc==2.* tensorflow-neuronx
python -m pip install pillow
```
- Create this compileNeuron2.py


```python
"""
Usage: python compileNeuron2.py --frozen_pb ./SOURCE_MODEL.pb --input_node_name='image' --output_node_name='Identity' --output_path ./SOURCE_MODEL_inf2
"""
import argparse
import numpy as np
#import tensorflow as tf
import tensorflow.compat.v1 as tf
tf.disable_v2_behavior()
import tensorflow_neuronx as tfnx
import shutil
from tensorflow.python.saved_model import signature_constants
from tensorflow.python.saved_model import tag_constants
import os
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--input_node_name", type=str, default="image", help="Name of input node name. Separate by , ")
parser.add_argument("--output_node_name", type=str, default="", help="Name of output node name. Separate by ,")
parser.add_argument("--output_path", type=str, default="/data", help="Path for storing compiled AWS tensorflow neuron model")
args = parser.parse_args()
input_node_names = args.input_node_name.split(",")
output_node_names = args.output_node_name.split(",")
# Save frozen graph to saved model
saved_model_dir = './frozen_graph_saved_model'
if os.path.exists(saved_model_dir):
  shutil.rmtree(saved_model_dir)
builder = tf.saved_model.builder.SavedModelBuilder(saved_model_dir)
with tf.gfile.GFile(args.frozen_pb, "rb") as f:
    graph_def = tf.GraphDef()
    graph_def.ParseFromString(f.read())
sigs = {}
input_tensor_shape = (1, 192, 192, 3)
np.random.seed(0)
with tf.Session(graph=tf.Graph()) as sess:
    # name="" is important to ensure we don't get spurious prefixing
    tf.import_graph_def(graph_def, name="")
    g = tf.get_default_graph()
    inputs = {}
    outputs = {}
    feed_dict = {}
    for one_input in input_node_names:
        input_tensor = g.get_tensor_by_name(f'{one_input}:0')
        inputs[one_input] = input_tensor
        intput_tensor_shape = input_tensor.shape
        print(f'intput_tensor_shape {intput_tensor_shape}')
        feed_dict = {one_input: np.random.rand(1, intput_tensor_shape[1], intput_tensor_shape[2], intput_tensor_shape[3])}
    for one_output in output_node_names:
        output_tensor = g.get_tensor_by_name(f'{one_output}:0')
        outputs[one_output] = output_tensor
    sigs[signature_constants.DEFAULT_SERVING_SIGNATURE_DEF_KEY] = \
        tf.saved_model.signature_def_utils.predict_signature_def(
            inputs, outputs)
    builder.add_meta_graph_and_variables(sess,
                                        [tag_constants.SERVING],
                                        signature_def_map=sigs)
builder.save()
# Load model
model = tf.compat.v2.saved_model.load(saved_model_dir)
model = model.signatures["serving_default"]
example_input = [tf.convert_to_tensor(feed_dict[s], np.float32) for s in input_node_names]
print(f"example input {example_input}")
#compile
model_neuron = tfnx.trace(model, example_input)
print("Running on neuron:", model_neuron(example_input))
print(model_neuron.on_neuron_ratio)
# save the model to disk to save recompilation time for next usage
model_neuron.save(args.output_path, save_format="tf")
```
run this to compile frozen graph to Neuron2 model


```bash
python compileNeuron2.py --frozen_pb ./SOURCE_MODEL.pb --input_node_name='image' --output_node_name='Identity' --output_path ./SOURCE_MODEL_neuron_inf2
```
create this benchmark_tflite.py 


```python
import os
# Set Environment
os.environ['NEURON_RT_NUM_CORES']='1'
import tensorflow as tf
import numpy as np
import argparse
import os
import tensorflow.neuron as tfn
from concurrent import futures
import time
from PIL import Image
parser = argparse.ArgumentParser(description="Tools for convert frozen_pb into AWS tensorflow neuron model.")
parser.add_argument("--frozen_pb", type=str, default="", help="Path for tensorflow frozen graph")
parser.add_argument("--test_image", type=str, default="./image-00001.jpg", help="input test image")
args = parser.parse_args()
# # Test running on an input image 
img = tf.keras.preprocessing.image.load_img(args.test_image)
input_image = tf.keras.preprocessing.image.img_to_array(img)
input_image = np.reshape(input_image, [1, 192, 192, 3])
# Test run tflite model
interpreter = tf.lite.Interpreter(model_path=args.frozen_pb, num_threads=1)
interpreter.allocate_tensors()
# Get input and output tensors.
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()
interpreter.set_tensor(input_details[0]['index'], input_image)
start_time = time.time()
iter_num = 100
for i in range(iter_num):
  interpreter.invoke()
  output_data = interpreter.get_tensor(output_details[0]['index'])
end_time = time.time()
elapsed_time = end_time - start_time
print(f'Avg inference time: {elapsed_time * 1000 / iter_num} ms')
```
run 


```bash
python benchmark_tflite.py --frozen_pb ./SOURCE_MODEL.tflite --test_image ./image-00002.png 
```
We get these results on Inf2

```
Neuron2 model: Avg inference time: 1.52 ms
Tflite: Avg inference time: 22.04 ms
```