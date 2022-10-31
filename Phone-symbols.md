Prak uses four ways to write phones:
* TextGrids are created in [Czech SAMPA](https://www.phon.ucl.ac.uk/home/sampa/czech-uni.htm)
* ```prak_prongen.py``` defaults to output in Czech-flavored IPA, as used in [*Segmentální plán češtiny*](https://books.ff.cuni.cz/edicni-rady-ff-uk/varia/segmentalni-plan-cestiny/) by Jan Volín & Radek Skarnitzl
* internally, prak uses FEE CTU phone encoding (```prak_prongen.py``` can optionally use it on the output)
* "slyš jak piš", or "hear as written" system is used in ```exceptions.txt```, exploiting mostly phonetic nature of the Czech orthography - hinting pronunciation of foreign words but not specifying all details of the phone sequence, suggesting "read as usual"



