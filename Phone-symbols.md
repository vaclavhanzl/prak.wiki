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

There are few additional symbols used:
* ```|``` is silence between words (of nonzero length, in acoustic match it would be 30ms or more)
* ```_``` is tight connection of words (zero space)
* ``` ``` (space) is two-alternatives choice, either ```|``` or ```_```
* ```.``` is an empty string, used as one of the alternatives (using dot to make the alternative visible)
* ```=``` is a seam inside a word

While this Czech-flavored IPA is great for presentation (using Unicode characters instead of just ASCII helps), using multiple characters for one phone and especially using the slur (e.g. ```o͡u```, not always well supported in computers even today) makes it less desirable as encoding for internal processing in computers.

## FEE CTU phone encoding
It is used internally in pronunciation generator. You will not encounter it unless you dig in the source code (or specify the ```-c``` option to ```prak_prongen.py```). It was designed to make life easier for a programmer:
* one phone is represented by exactly one character
* characters are selected from normal letters used to write Czech (no IPA symbols used)

You can see this encoding [here in the source code](https://github.com/vaclavhanzl/prak/blob/main/prongen/prak_prongen.py#L479), together with the corresponding Czech-flavored IPA symbols.

## Slyš jak piš
This is of course not exactly a phone encoding (as are the other three options above) as it cannot be used to write an arbitrary sequence of phones, you can just suggest the right sequence by non-standard orthography (very simplified one, like very small child would use it). 
It is the same system as sometimes used for English, like *Arkansas is pronounced ar-kuhn-saw* and *pronunciation is pronounced pro-nun-see-ay-shon*,
but the Czech language has very regular pronunciation so this "newspaper respelling" is much easier to do. (Well, 1500 lines of python code in Prak part covering the basics of the Czech "regular" pronunciation make this claim a bit questionable...)

This system is used in [```exceptions.txt```](https://github.com/vaclavhanzl/prak/blob/main/exceptions.txt).




