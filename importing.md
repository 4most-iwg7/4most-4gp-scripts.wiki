# Importing spectra into 4GP

The scripts in the `src/scripts/import_grids` directory demonstrate how we import spectra from other data
formats into 4GP.

In practice you will need to modify these scripts for your own needs, since you'll need to add some code to read the spectra from whatever data file you currently have them in.

The key points to note are as follows:

* We first instantiate the class `SpectrumLibrarySqlite` which creates a new spectrum library to hold our synthesised spectra. This takes two arguments: `path` specifies the path to the directory to store the library in, while `create` specifies whether to create a new library (if True), or open an existing library (if False). An error is thrown if you try to overwrite an existing library, or open a library which doesn't exist. The `create` argument is a useful sanity check.

* You can open your spectra as a 4GP `Spectrum` object using a method such as `Spectrum.from_file`, which expects an ASCII text file.

* Call the `insert` method on the spectrum library you created to inside the `Spectrum` object you have just created into a spectrum library on disk.