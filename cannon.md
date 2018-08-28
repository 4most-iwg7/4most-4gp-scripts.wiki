# Using 4GP to run the Cannon

The script we use for running the Cannon within the 4GP framework is `src/scripts/test_cannon/cannon_test.py`.

Although it is relatively simple to write your own script which calls the `fourgp_cannon` module, the script we provide is already very flexible and probably does what you need.

The command line options that you can pass to this script are listed below. If you'd like to see some examples of how
to call it, the scripts in the directory `src/scripts/test_cannon/examples` directory list the wide variety of
shell commands we've used to run most of the tests we've ever done.

* **--test** - The name of the library of spectra to test the trained Cannon on. 4GP will expect to find the library in the path `4most-4gp-scripts/workspace` in the subdirectory with the specified name. Optionally you can place square brackets after the name of the library and supply a comma-separated list of metadata constraints, e.g.: `my_library[Teff>6000]`.

* **--train** - The name of the library of labelled spectra to train the Cannon on. As above, 4GP will expect to find the library in the path `4most-4gp-scripts/workspace` in the subdirectory with the specified name. Metadata constraints are allowed here also.

* **--labels** - List of the metadata labels the Cannon is to estimate.

* **--description** - Supply a short string describing what test you are running. This can be anything you like, but it gets copied into the output file for tagging purposes.

* **--censor** - Optionally supply the filename of a line list, in which case the Cannon only looks at narrow windows of the spectra around the lines of the elements whose abundances it is trying to estimate. The recommended value of this is `line_list_filter_2016MNRAS.461.2174R.txt`.

* **--output-file** - The filename to write output data files to. In practice, three data files are produced: two `JSON` files listing the parameters derived for each star, and a `cannon` file which contains the trained Cannon's internal state which can be subsequently reloaded.

* **--reload-cannon** - Use this option to skip the training step, and reload a Cannon that we've previously trained (which can save time). Note that you **must** also set the `--train` command line argument to the **identical** library you originally trained on, otherwise your results will be garbage. If in doubt, don't use this option. Training the Cannon doesn't take that long anyway.

* **--assume-scaled-solar** - If specified, we assume scaled solar abundances for any elements which don't have abundances individually specified for stars in the training set. Possibly useful for working with incomplete training sets, but generally this results in the Cannon being trained on dodgy data.  **Not recommended**

* **--no-assume-scaled-solar** - If specified, we do not ever assume scaled solar abundances where training stars have incomplete abundance data. We reject any training stars which have missing labels. **Default; Recommended**

* **--multithread** - Use multiple thread to speed Cannon up. Recommended if you want results any time soon. **Default; Recommended**

* **--nothread** - Do not use multiple threads - use only one CPU core. Not recommended unless you are short of RAM and run out of memory easily.

* **--interpolate** - Allow the test and training spectra to be specified on different wavelength rasters, and resample the test spectra on the training spectra's wavelength raster. **Not recommended** unless you know why you're doing this.

* **--nointerpolate** - Insist that the training and test spectra must be specified on a common raster of wavelengths. Do not interpolate the test spectra onto a different raster. **Default; Recommended**

* **--tolerance** - A parameter which is passed to the scipy optimisation routines as `xtol` to determine whether they have converged. Do not change this unless you know what you're doing.

## Interpreting the output

The easiest way to visualise the output from `src/scripts/test_cannon/cannon_test.py` is to use the [visualisation](visualisation.md) scripts.

If you want to analyse if yourself, you will need to load the JSON data file into a tool of your choice. JSON is a widely used data serialisation format which many programming languages support, including python's `json` module.

The JSON data structure has the following elements:

* **train_library** - The name of the training library used. Identical to the --train command line argument you passed to the script.

* **test_library** - The name of the test library used. Identical to the --test command line argument you passed to the script.

* **tolerance** - The fitting tolerance used. Identical to the --tolerance command line argument you passed to the script.

* **description** - A description of the test you were running. Identical to the --description command line argument you passed to the script.

* **assume_scaled_solar** - A flag indicating whether the --assume-scaled-solar command line argument was used.

* **line_list** - A copy of whatever you passed as the --line-list command line argument.

* **start_time** - The unix time at which the Cannon started the training step.

* **end_time** - The unix time at which both the training and test steps were completed.

* **training_time** - The number of seconds taken to train the Cannon.

* **labels** - A list of the labels that the Cannon was asked to fit.

* **wavelength_raster** - A list of all the wavelengths in the training spectra.

* **censoring_mask** - A dictionary of the masks used for each label if censoring if enabled.

* **spectra** - A list of dictionaries containing the results for each test spectrum. For each spectrum, the
sub-dictionary `cannon_output` contains the Cannon's estimated values of each label. The sub-dictionary
`spectrum_metadata` contains all of the metadata that was associated with each test object, if it exists.
The metadata fields `Starname` and `uid` are also provided, to make to easy to work out which spectrum is which.
