# Vocabulary

- video
  - video file or video path
  - json file or json path that contains a key `frames`
- frame
  - image file or image path
  - list of skeletons
- skeletons
  - list of skeletons
- skeleton
  - dict that contains `keypoints` but can also contains `box`, `score`, `id_*****`
- keypoints
  - keypoints from a skeleton as a set of (x, y) coordinates. They can contain head keypoints or neck keypoints.
  - keypoints from a skeleton as a set of (x, y, confidence) coordinates. They can contain head keypoints or neck keypoints.

# Installation

## Hardware accelerated Torch

You can install torch and torchvision **with cuda** via pip. Get the pip install command from [the official website](https://pytorch.org/get-started/locally/).

## tactus-data

You can create an editable install of this library ([see more](https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs)) with the following command:

```bash
python -m pip install -e .
```

The library will be added to your Python's import path and  you will be able to import this package from anywhere using

```python
import tactus_data
# or
from tactus_data import ...
```