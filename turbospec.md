# Using Turbospectrum to synthesise spectra

The python scripts in the `synthesize_grids` directory demonstrate how we synthesise spectra using Turbospectrum.

In practice you will need to modify these scripts for your own needs, since you'll need to add some code to read the stellar parameters of the stars you want to synthesise from whatever data file you currently have them in.

Taking the script `synthesise_ahm2017.py` as an example, the key points to note are as follows:

* The first 220 lines of this script are boiler-plate which reads command line arguments supplied by the user, and extracts stellar parameters from a data file. The use of 4GP starts on line 221.

* We first instantiate the class `SpectrumLibrarySqlite` which creates a new spectrum library to hold our synthesised spectra. This takes two arguments: `path` specifies the path to the directory to store the library in, while `create` specifies whether to create a new library (if True), or open an existing library (if False). An error is thrown if you try to overwrite an existing library, or open a library which doesn't exist. The `create` argument is a useful sanity check.

* We then instantiate the class `TurboSpectrum` which actually synthesises spectra. This takes various arguments, specifying the file path to the Turbospectrum binary, to the MARCS grid it is to use, to the line lists, etc.

* The `configure` method on the `Turbospectrum` instance is used to set all the stellar parameters, abundances, wavelengths ranges, spectral resolution, etc, that Turbospectrum needs to synthesise a spectrum. You do not need to specify all of these. If you leave some settings blank, they remain unchanged.

* The `synthesise` method on the `Turbospectrum` instance does the actual synthesis, and returns a JSON structure containing lots of information about Turbospectrum's performance. One of the fields `output_file` tells you where you can find the output that Turbospectrum produced.
 
* You can open the output from Turbospectrum as a 4GP `Spectrum` object, by passing the `output_file` field to the `Spectrum.from_file` method.

* Call the `insert` method on the spectrum library you created to inside the `Spectrum` object you have just created into a spectrum library on disk.