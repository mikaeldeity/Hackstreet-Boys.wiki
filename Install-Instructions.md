### INSTALL

**Face to Mesh requires to be installed:**

Dynamo 2.0+

MeshToolkit _from Dynamo Package Manager_

IronPython 2.7 _in C:\Program Files (x86)\IronPython 2.7_

Python 3.7 _in C:\Python37_

Face-Align

eos

**Copy contents of release folder in your user AppData/Local folder**

run **InstallPythonLibs.bat** to install dependencies

copy MeshToFace.dyf to your Dynamo Packages folder _AppData\Roaming\Dynamo\Dynamo Core\2.0\packages_

***

manual install:

**### EOS Install**

### Morphable Face Model fitting library

https://github.com/patrikhuber/eos

**Install EOS**

pip install eos-py

**NO DEPENDENCIES**

***


### **FACE ALIGN Install**

https://github.com/1adrianb/face-alignment


**Install Pytorch:**

pip3 install https://download.pytorch.org/whl/cpu/torch-1.0.1-cp37-cp37m-win_amd64.whl

pip3 install torchvision


**Install Face Alignment:**

pip install face-alignment


**DEPENDENCIES (automatically installed with pip, if packaged in a portable library need to be prepared)**

torch

torchvision

pillow

numpy

six

opencv-python

tqdm

scikit-image

scipy

PyWavelets

imageio

networkx

decorator

face-alignment

