# Continuum normalisation

All of the tests we have run on the Cannon so far have been on continuum normalised spectra.

In due course, we intend that 4GP will be able to run the Cannon on spectra which have not already been continuum
normalised.

In preparation for this, the `fourgp_cannon` module includes various wrappers to the Cannon:

`CannonInstance_2018_01_09` -- a version of the Cannon which requires both training and test spectra to have already
been continuum normalised. It is recommended that you always use this wrapper.

`CannonInstanceWithRunningMeanNormalisation_2018_01_09` -- a version of the Cannon which expects both training and
test spectra to be flux normalised. Before passing them to the Cannon, it performs running-mean normalisation, meaning
that the flux in each pixel is divided by the average flux in a window of width 300 pixels centred on the pixel being
normalised. This is similar to the normalisation used by Anna Ho in LAMOST. It has shown some promise when tested on
synthetic spectra, but we have not tried it on real observed spectra. Here be dragons.

`CannonInstanceWithContinuumNormalisation_2018_01_09` -- a version of the Cannon which expects both training and
test spectra to be flux normalised. Before passing them to the Cannon, it fits a low-order polynomial through all
the pixels to attempts to normalise the spectrum with this polynomial. This is a really naive thing to do and
unsurprisingly produces terrible results.

#### Summary

The 4GP pipeline doesn't reliably do continuum normalisation yet. You should use the `CannonInstance_2018_01_09`
class, and expect to have to normalise your own spectra first.
