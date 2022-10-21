We certainly want to fix any bugs, just let us know! Description what happened certainly helps but you can easily help us even more to reproduce and fix bugs.

If praat fails running the 'system' command, problem is either in the installation or in the python part of prak. In either case, looking into the ```prak/tmp``` folder will reveal more. We need to know what is in the file ```prak/tmp/prak_invocation.log```. The file may contain python stacktrace, something like:
```
Traceback (most recent call last):
  File "/home/hanzl/f-w/prak/prak.py", line 95, in <module>
    phone_tier, word_tier = acmodel.nn_acmodel.align_wav_and_text_using_model(args.in_wav, text, model)
  File "/home/hanzl/f-w/prak/acmodel/nn_acmodel.py", line 739, in align_wav_and_text_using_model
    compute_word_tier(hmm)
  File "/home/hanzl/f-w/prak/acmodel/nn_acmodel.py", line 680, in compute_word_tier
    word = hmm.words[w_i]
IndexError: list index out of range
```
If you see something similar and it is not just missing import files (like missing pytorch or torchaudio, which would be installation problem), preferably share the whole ```prak/tmp``` folder with us (e.g. as a zip file). Apart from log, it contains also the input TextGrid and input wav. Having these, developers can quite likely reproduce the bug, which means very good chance to fix it soon.