You do not have to train anything to use Prak for alignments of Czech.
Prak installation comes with an already trained acoustic model (.pth file).
But if you want to train your own model, you certainly can.

The main training tool is a Jupyter notebook [`NN_Train_Align.ipynb`](https://github.com/vaclavhanzl/prak/blob/develop/acmodel/NN_Train_Align.ipynb) (use the develop branch).
The notebook is self-documenting, you can first just look at it to get an idea what is going on.
Read [Chicken egg, or Baum Welch](Chicken-egg,-or-Baum-Welch) for explanation of relation between time aligned data and acoustic model.
If you understand Czech (or feel adventurous), look also at [these slides](https://docs.google.com/viewer?url=https://raw.githubusercontent.com/vaclavhanzl/presentations/main/prak/Prak.pdf) (from slide 42).

You need training data - recordings with transcripts (like one sentence per audio file). Transcript is a plain text, no time alignment of words of phones is needed, it will be deduced by the training process itself. Good source of free data for many languages is [CommonVoice](https://commonvoice.mozilla.org/en/datasets). Download the latest Common Voice Corpus for your language. The notebook [`Prepare_Training_Data.ipynb`](https://github.com/vaclavhanzl/prak/blob/develop/acmodel/Prepare_Training_Data.ipynb) will prepare the data for training.

You can use GPU (one of those big ones used by gamers) with CUDA support to train faster but training works even without it. On new Apple hardware with M1 or M2 ARM chips, you might be able to speed things up using CUDA support for it.

Training uses Pytorch which you likely already installed with Prak (if not, follow the [README](/vaclavhanzl/prak/blob/main/README.md) installation instructions for your platform). Then add few more packages:
```
mamba install pandas jupyter
```

Training is done using a Jupyter notebook. Run Jupyter server:
```
jupyter-notebook
```
It will automatically open a page in your browser (if not, follow instructions in the terminal). Find file `prak/acmodel/NN_Train_Align.ipynb` and click on it. Then you can execute each cell by `Shift-Enter`.

You need to change at least the path configuration pointing to folder where you prepared the CV data (you can use `Prepare_Training_Data.ipynb` or manually convert mp3s to wavs and also prepare a .tsv file according to description in the notebook). Unless you train models for Czech, you also need to edit python source code and replace the Czech pronunciation generator with something else (e.g. use pronunciation lexicon or some form of G2P for your language) and replace the list of phones.

## What models to train
Whatever you like, of course. Here are some hints:
* Repeat training of the current Prak production model to verify your training process.
* Train Czech model with the latest version of CommonVoice. Might slightly improve performance.
* Train Czech model with additional training data. See slide 60 [here](https://docs.google.com/viewer?url=https://raw.githubusercontent.com/vaclavhanzl/presentations/main/prak/Prak.pdf) for other available free Czech corpora. If you happen to have commercial corpora like SpeechDat or SpeeCon, these would likely work great.
* Train many-languages IPA phoneset on a mix of CV languages. You could use a G2P embedded in Praat. This is an interesting option which might produce a useful way to improve Praat's own alignment in a very backward-compatible way, getting more precision and adding just one NN model to Praat's distribution (and few C++ procedures).
* Train model as character-based instead of phone-based. You would not get phone alignment but only a word level alignment (well, even sub-word) but you would not have to mess with a [G2P for the language you want](/vaclavhanzl/prak/wiki/G2P,-pronunciation-generators). You could just hack the current Czech G2P to simply return letters of a word as its pronunciation. It is of course questionable whether the current overly simplistic NN model would still work when misused this way but my guess is it would.
* Use other modern structure for a NN AM. We used the most simplistic approach which still worked, leaving many modern shiny options for you. [Transformer](https://jalammar.github.io/illustrated-transformer/) is an option.
* Train other language than Czech. This currently requires rather strong determination to meddle with the python source code.
* Train multi-language model, sharing (hopefully the bigger) part of coefficients between languages. This might be another option for inclusion in Praat itself, limiting the otherwise prohibitive multitude of models.

## Share with others
If you create something useful (code, models) and can share it, do so! Please see [Developer's guide](/vaclavhanzl/prak/wiki/Developer's-guide) for some related technicalities.

If you create useful models, please think twice where to put them. We generally try to avoid saving experimental models in long-lived branches (main, develop) of the Prak repository as the data burden then stays with us forever, even if you delete or replace them in later commits. This increases repository clone times and adding and deleting many models would make things unbearable.

There is another repository [prak-models](https://github.com/vaclavhanzl/prak-models) which can be used as a submodule. If history in this repository ever becomes too large, we can make a whole new repository like prak-models-2.


