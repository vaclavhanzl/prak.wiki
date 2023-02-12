[Montreal Forced Aligner](https://montreal-forced-aligner.readthedocs.io/en/latest/index.html) (MFA)
is on of the [other aligners](/vaclavhanzl/prak/wiki/Other-Aligners) we examined.
While we did not find MFA suitable for a casual use by Czech students, we agree that this project is certainly worth attention. Here is what we learned about it.

MFA is based on Kaldi. If you already [installed Prak](/vaclavhanzl/prak/wiki/Prak-installation-details), you can get MFA this way:
```
mamba create -n montreal
mamba activate montreal
mamba install montreal-forced-aligner
```
It will automatically install Kaldi as a dependency (you do not have to compile Kaldi yourself). You will also need to download models from the [repository](https://github.com/MontrealCorpusTools/mfa-models), e.g.:
```
mfa model download dictionary czech_mfa
mfa model download g2p czech_mfa
mfa models download acoustic czech_mfa
```

However following more instructions just leads to crashes and complaints about incompatibility between models and MFA version. For sure one could make it work finally but we gave up. We instead examined the downloaded models themselves and concluded that phone set design would also need more attention to make MFA useful in Czech phonetics. Any serious use in phonetics should probably start by training yet another model for Czech.

### The 'cv' models
These are trained on CommonVoice, like Prak is. The phone set (and pronunciation dictionary) however has numerous issues:
* authors invented new Czech diphthongs [auː] and [ɛuː]. These are most often seen at word composition seams, like "neúplná" [n ɛuː p l n aː]. Given that such "diphthongs" are best pronounced with a glottal stop in the middle, we dare to disagree.
* phones for voiced variants of "c" and "č" are missing altogether
* does not distinguish voiced and voiceless "ř"
* does not consider voiced allophone [ɣ]
* does not detect glottal stop [ʔ]

### The 'mfa' models
These look much more serious than the 'cv' ones. The 'mfa' acoustic model training uses more data, including data available for a (rather big) fee. Phone set is more carefully designed but there are still slight issues:
* phone for voiced variant of "c" is missing
* does not distinguish voiced and voiceless "ř"
* does not consider voiced allophone [ɣ]
* does not detect glottal stop [ʔ]
* phoneset lists [i] but it is never used in the dictionary (it uses [ɪ])



