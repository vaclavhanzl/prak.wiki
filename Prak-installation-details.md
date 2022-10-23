Prak [README](https://github.com/vaclavhanzl/prak) already has quite elaborated instructions. If you need to know more, here we go.

## Prerequisities
You need to install these prerequisities:
* [python3](https://www.python.org/)
* [PyTorch](https://pytorch.org/) with **torchaudio** (CPU version is enough, choose Conda or Pip)

There are many ways to do it and the sites above document them very well. (README suggests mambaforge but there are many alternatives.)

## Verify that pytorch is available

You can verify that packages are really available. With activated virtual environment, run python:
```
python3
```
and at the ">>>" prompt type:
```
import torch
import torchaudio
```
If no errors appear, you won! Quit python with Ctrl+D (^D) and try **prak**.