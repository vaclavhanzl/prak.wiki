Prak uses four ways to write phones:
* TextGrids are created in [Czech SAMPA](https://www.phon.ucl.ac.uk/home/sampa/czech-uni.htm)
* ```prak_prongen.py``` defaults to output in Czech-flavored IPA, as used in [*Segmentální plán češtiny*](https://books.ff.cuni.cz/edicni-rady-ff-uk/varia/segmentalni-plan-cestiny/) by Jan Volín & Radek Skarnitzl
* internally, prak uses FEE CTU phone encoding (```prak_prongen.py``` can optionally use it on the output)
* "slyš jak piš", or "hear as written" system is used in ```exceptions.txt```, exploiting mostly phonetic nature of the Czech orthography - hinting pronunciation of foreign words but not specifying all details of the phone sequence, suggesting "read as usual"

## Czech SAMPA
It is an attempt to aid computer processing of phones by encoding IPA symbols by visually similar sequences of ASCII symbols. The same way as the IPA may be slightly specialized when used in a limited context of just one language, SAMPA also has specializations for individual languages, trying to balance staying universal in wider context and practical enough in local context. 

Creating Czech SAMPA was a requirement of the [Czech SpeechDat(E) Database](http://catalog.elra.info/en-us/repository/browse/ELRA-S0094/) so the team of the Czech scientists working on SpeechDat(E) codified it as a standard which found some use. Rather heroic effort in discussions avoided it to be even more awkward than it is, but it is awkward, for the following reasons:
* IPA itself was initially created without much considerations for Czech
* ASCII, likewise, was created as a standard mostly for English
* Combining these two things is already bad enough but in the original SAMPA design it was unfortunately complemented by utmost disregard of usual use of characters in programming languages (especially backslash).

So we have "děd" transcribed as ```J\et``` and maybe, in some programming language, have to write ```J\\et```. Bear with us. Should something better emerge as a standard, prak can be easily modified to use it in TextGrids.

## Czech-flavored IPA
Czech-flavored IPA, as used in *Segmentální plán češtiny*, is certainly a successful effort to balance IPA international advantage and Czech practical usability. Prak uses it in terminal output of ```prak_prongen.py```:

![prongen terminal output](https://github.com/vaclavhanzl/prak/blob/main/prongen/doc/images/example_output.svg)


