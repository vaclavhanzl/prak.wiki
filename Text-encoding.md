In a nutshell:
* Prak uses unicode utf-8 in NFC.
* If prak encounters NFD at the input, it prints warning and converts text to NFC.
* Prak also deletes any BOM found at the start of any line.
* Prak works with any combination of CR and LF.
