---
layout: post
title: "How to Set Python Virtual Environment for Unreal Engine"
permalink: /_posts/PythonVenvUE
---

- Find th UE bundled python version. In Editor, switch to python mode,  then run
`import sys; print(sys.version)`

For UE5.6.1 get

```
3.11.8 (tags/v3.11.8:db85d51, Feb  6 2024, 22:03:32) [MSC v.1937 64 bit (AMD64)]
```

- On Windows, create python3.11 venv

```
"C:\Program Files\Epic Games\UE_5.6\Engine\Binaries\ThirdParty\Python3\Win64\python.exe"  -m venv C:\Users\Administrator\VirtualEnvs\metahuman_ue56_py311

"C:\Users\Administrator\VirtualEnvs\metahuman_ue56_py311\Scripts\activate"
python.exe -m pip install --upgrade pip
# install your packages, e.g.
pip install opencv-python mediapipe==0.10.7 scipy numpy
```

In UE editor python cli, run your python scripts
