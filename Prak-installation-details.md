Prak [README](https://github.com/vaclavhanzl/prak) already has quite elaborated instructions. If you need to know more, here we go.

## Prerequisities
You need to install these prerequisities:
* [python3](https://www.python.org/)
* [PyTorch](https://pytorch.org/) with **torchaudio** (CPU version is enough, choose Conda or Pip)

There are many ways to do it and the sites above document them very well. (README suggests mambaforge but there are many alternatives.)

## Verify that pytorch is available

You can verify that packages are really available. With activated virtual environment (e.g. in Miniforge Prompt on Windows, or after "mamba activate" on Mac), run python:
```
python3
```
and at the ">>>" prompt type:
```
import torch
import torchaudio
```
If no errors appear, you won! Quit python with Ctrl+D (^D) and try **prak**.

## Use v1, not main
The main branch has all the code but NOT the trained acoustic model. We still search for a good and easy way to
deliver it to you. Currently the model is added in the **v1** branch. So do not forget:
```
git checkout v1
```
(This trickery should avoid cumulation of old models in prak git repo. Branch can be deleted on github. Commit in main cannot. I hate this solution and consider using [prak-models](https://github.com/vaclavhanzl/prak-models) submodule as an alternative. Yes, I hate exposing general public to git submodules, too. Just wanted to tell you what are the choices :) )

## Download via git or zip?
Certainly via git! The only reason for zip might be that you do not have git installed. With git, you get super easy updates using just:
```
git pull
```
If you initially downloaded zip, it still pays off to [install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and use it for all the future updates.

## Install at different location
The secret kept from the general public is that you can in fact put both **mambaforge** and **prak** anywhere you want. Just update configuration paths in the beginning of [prak/prak_align_phrase.praat](https://github.com/vaclavhanzl/prak/blob/main/prak_align_phrase.praat) (that's the script which you will add on the **Align by prak** button in **praat**, so you will have it open in praat script editor anyway). There is something like:
```
       prak$ = "C:\prak"
       mambaforge$ = "C:\mambaforge"
```
Feel free to change it for example to:
```
       prak$ = "C:\Users\Ferda\prak"
       mambaforge$ = "C:\Users\Ferda\mambaforge"
```
There is also location of the file with additional pronunciation rules (which you may add there), by default it is in the prak folder:
```
       exceptions$ = prak$ + "\exceptions.txt"
```
but you can put it elsewhere, just change the ```exceptions$``` variable.

As you see, on Windows things are by default directly in the root of disk ```C:\```.
For Mac and Linux this is different, default is your home folder:
```
       prak$ = "~/prak"
       mambaforge$ = "~/mambaforge"
```
and you can reconfigure this as well if you wish.





