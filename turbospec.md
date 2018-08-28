# Using Turbospectrum to synthesise spectra

The python scripts in the `src/scripts/synthesize_samples` directory demonstrate how we synthesise spectra using
Turbospectrum.

In practice you will need to modify these scripts for your own needs, since you'll need to add some code to read the
stellar parameters of the stars you want to synthesise from whatever data file you currently have them in.

Taking the script `synthesise_galah.py` as an example, the key points to note are as follows:

* The `Synthesizer` class within the script `base_synthesizer.py` packages up a lot of boiler-plate code which reads
command line arguments supplied by the user, such as the name of the spectrum library to place the synthesised spectra
into.

* Lines 36-103 extracts the stellar parameters from a data file and populates them into a data structure.

* The call to `synthesizer.create_spectrum_library()` on line 112 actually synthesises the spectra.

To see an even simpler example, look at `synthesise_demo_stars.py`, which synthesises a handful of stars with
explicitly listed stellar parameters, but no abundances individually set.
