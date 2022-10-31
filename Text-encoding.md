In a nutshell:
* Prak uses unicode utf-8 in NFC.
* If prak encounters NFD at the input, it prints warning and converts text to NFC.
* Prak also deletes any BOM found at the start of any line.
* Prak works with any combination of CR and LF.

## What is Unicode and utf-8
Unicode is a character set of all characters of the world. Computers manage it quite well today so there is no reason to use one-country-only character sets anymore (like Latin-2).

Encoding utf-8 is a clever way to encode Unicode in such a way that old good ASCII characters remain encoded exactly the same as they were 50 years ago. That's called backward compatibility. Any sane engineer will choose utf-8.

There is also utf-16. You open it in an editor expecting ASCII and see just garbage. Windows engineers have that strange love for incompatible things, so you may encounter it on Windows and **praat has it as a default on Windows**. Just switch your praat to utf-8.

## What is NFC and NFD
Unicode has two ways to represent letters with accents:
* as one character which happens to have accent as its integral part (NFC, composed)
* as two characters: letter + accent (NFD, decomposed)

As long as all the accented letters you need do exist in Unicode in a composed form (very likely), NFC is an obvious choice.

NFD is not a total nonsense - it is like, say, driving on the left side. As long as everybody else on your island agrees, it works. But do not try it here. Decomposed characters can arise (you guessed it) on Windows, popping up for no particular reason. It you cut-n-paste text around, you can have NFD parts in otherwise fine NFC text and **it looks exactly the same and certainly leads to bugs**. When prak encounters NFD (in TextGrid or in exceptions.txt), in converts it to NFC and prints a lengthy and very fair warning.





