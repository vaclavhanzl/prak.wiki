### Praat's own aligner
When you edit sound with textgrid and select interval with text in tier `xxx`, menu item **Interval / Align interval** (or **Ctrl-D**) will create word and phone alignments in tiers `xxx/word` and `xxx/phon`. The good thing is that it works for many languages and might align one word sort of OK. The bad thing is that time alignment will be likely quite bogus if you try it on few sentences.

The method used is quite interesting. As you can see in Praat's source code, menu item callback [menu_cb_AlignInterval](https://github.com/praat/praat/blob/master/foned/TextGridArea.cpp#L1344) calls [TextGrid_anySound_alignInterval](https://github.com/praat/praat/blob/master/fon/TextGrid_Sound.cpp#L146) which in turn calls [SpeechSynthesizer_Sound_TextInterval_align](https://github.com/praat/praat/blob/master/dwtools/SpeechSynthesizer_and_TextGrid.cpp#L477) which synthetises the speech from text and then DTW aligns it! Where Prak uses 14 hours of real speech to estimate the acoustic model, Praat's aligner uses few seconds of synthetic speech. Given this fact, the result is actually quite amazing (but limited to very short text, likely one word). Possibly some Prak-like NN model could help Praat, some ideas are in [NN model training, section What models to train](/vaclavhanzl/prak/wiki/NN-model-training#what-models-to-train).

### Prague Aligner
This is a HTK-based aligner which was in common use for Czech before Prak.

### Montreal Forced Aligner
[Montreal Forced Aligner](https://montreal-forced-aligner.readthedocs.io/en/latest/index.html) (MFA)
is a huge project based on Kaldi. We tried to follow instructions and install MFA and download pre-trained models and align one Czech recording from the command line. MFA finally unleashed an industrial-scale preparations, generated some 1500 temporary files and crashed. While we believe that a lot of good work of many people went into MFA, the result seems to be out of the reach of a mere student of Czech phonetics - which explains why we did not hear about a single one using it. [See details](/vaclavhanzl/prak/wiki/Details-of-the-Montreal-FA) if interested.

### Alphabetical list of various other aligners
* [EasyAlign](http://latlcui.unige.ch/phonetique/easyalign/easyalign_unpublished.pdf) by Jean-Philippe Goldman, HTK-based
* [MAUS](https://www.bas.uni-muenchen.de/Bas/BasMAUS.html), The Munich Automatic Segmentation System (I do not see Czech in the list of languages on their web service. German users seem to like it.)
* [Praatalign](https://github.com/dopefishh/praatalign) by dopefishh & emmakristina



# Character based aligners
Using graphemes instead of phones (or phonemes) has and obvious advantage: G2P (grapheme to phoneme) conversion is not needed. And obvious disadvantage: You do not get phone alignment, just a word or sub-word one. For the basic orientation in a recording this may be enough. For a phonetic research it is not. While the traditional speech recognition tools like HTK and Kaldi worked with phones and thereby provided the phone alignment as a side effect, the modern tools like wav2vec or Whisper omit the phone level altogether.

### Wav2vec2 based alignment
On Pytorch website, there is a tutorial
[Forced Alignment with Wav2Vec2](https://pytorch.org/audio/main/tutorials/forced_alignment_tutorial.html#forced-alignment-with-wav2vec2)
which describes in detail how to do a character-based alignment with wav2vec2 ASR.

