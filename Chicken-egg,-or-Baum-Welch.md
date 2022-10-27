Acoustic model looks at point in speech and says which phone it is. If we have it, we can compute time alignment of phones and speech.

Alignment of speech and phones allows us to collect example sounds of phones. Having enough examples, we can create the acoustic model.

... -> AM -> alignment -> AM -> alignment -> ...

But - what if we have none? Fake it until we make it! Starting with very bogus alignments, we just go in this loop until things work. And we have both the chicken and the egg, both nice and shiny.

In the HMM GMM world, this is called Baum-Welch reestimation. We do the same thing with NN AM.
