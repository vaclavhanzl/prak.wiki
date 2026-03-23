**mamba is not found when you attempt to install pytorch**
> → install mamba through conda as in the first command in the windows installation instructions, then proceed

***

**I installed everything successfully, but Praat is giving me weird errors**

1) try aligning just one word with no diacritics

> → works? ok, let's move on.

> → doesn't work? check your file paths in the align script. For example, you may have mambaforge or prak in a different folder. If you don't see mambaforge at all, look for a folder called miniforge3 and either change the path to that or rename the folder to "mambaforge".

2) try aligning just one word with diacritics

> → works? ok, continue

> → error? Check that text reading and text writing preferences in Praat are utf-8 and try again

3) try aligning a longer recording

> → works? ok, now just try with gradually longer recordings

> → error? If using HuBERT, try switching to CV-model if it helps, otherwise see below

***

**Everything works great, but if I align super long recordings, I get this error...?**

> align shorter recordings, switch to prak-CV model or try on a better computer

***

**I did absolutely everything right, checked every possible mistake, but it still doesn't work.**

> → Do not send the authors screenshots of Praat errors or such, that is usually useless. Unless there is actually an issue with your Praat installation and in that case, that has nothing to do with Prak itself.

> → Take a look in the prak folder. Find the folder called tmp, open it and look into the invocation.log file to see if there are any clues what went wrong.

> → Try asking AI for help, take a coffee break to see if inspiration strikes or fuss around with the installation (and track what you are doing!)

> → If you come up with the solution to your problem, share it with others in the [discussions forum](https://github.com/vaclavhanzl/prak/discussions) to help everyone who might be having the same issue!
