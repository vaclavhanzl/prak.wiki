Prak pronunciation generator covers just the "regular" part of it. It is very meticulous in considering possible assimilations  (of various kinds), considering glottal stop presence etc., basically it does mostly right what is "logical" in Czech pronunciation (even in cases where this logic is rather involved). But Prak has very limited lexical knowledge. Where such knowledge is necessary to get pronunciation right, Prak needs your help.

File [```prak/exceptions.txt```](https://github.com/vaclavhanzl/prak/blob/main/exceptions.txt) is a place where you can provide this help. This file is consulted when Prak is invoked from Praat. If you want to use some other file, change it in [```prak/prak_align_phrase.praat```](https://github.com/vaclavhanzl/prak/blob/main/prak_align_phrase.praat), the script which you've put on the **Align by Prak** button. Just edit the line
```
exceptions$ = prak$ + "\exceptions.txt"
```
to something else, like
```
exceptions$ = "C:\Users\Ferda\Ferduv_slovnik_vyjimek.txt"
```

In the ```exceptions.txt``` file (or other file you configured), you can use simple rules for foreign words.



