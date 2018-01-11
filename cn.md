# Continuum normalisation

In due course we intend that 4GP will be able to run the Cannon on spectra which are not continuum
normalised, using an iterative scheme to fit the continuum profile and stellar parameters simultaneously.

The `CannonInstance` class within the `fourgp_cannon` module has two methods, `fit_spectrum` and
`fit_spectrum_with_continuum` designed to work on continuum normalised and unnormalised
spectra respectively.

Currently, this is still work in progress however. **Do not** use the `fit_spectrum_with_continuum`
method as it produces bad results.

You should always use the `fit_spectrum` method and supply and continuum normalised spectrum.