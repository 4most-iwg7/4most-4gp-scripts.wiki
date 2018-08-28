# Code layout

The python scripts in this repository demonstrate how to use the modules provided by
[4most-4gp](https://github.com/dcf21/4most-4gp).

To see how to do a particular task, select the relevant page of this Wiki from the sidebar on the right hand side.

The layout of the files within the git repository are arranged as follows.

#### Root directory

In the root directory, you will find:

`docs` -- Reports that IWG7 have published on the development of 4GP.

`src` -- The source code for all of the 4GP scripts.

`update_everything.sh` -- A helpful code for quickly installing all the 4GP python modules into a python virtual environment

Once you have run some tests, you will additionally find:

`output_data` -- This directory is the default location where we store scientific results.

`output_plots` --  This directory is the default location where we store plots as they get created.

`workspace` -- This is the directory where all our spectrum libraries get stored by default.

#### src/scripts

All of the python scripts you are likely to use are in the directory `src/scripts`:

`synthesize_samples` -- The scripts in here synthesise spectra using Turbospectrum.

`degrade_spectra` -- Functions for taking high-resolution synthetic spectra, and making mock 4MOST observations from them. This is conventionally done using 4FS, which contains the best description of 4MOST's instrumental characteristics. However, there are also functions for adding simple Gaussian noise, etc.

`test_cannon` -- Run the Cannon on a library of training objects, and a library of test objects.

`visualisation` -- Scripts for producing scientific plots of the output of the scripts above.

`export_spectra` -- Turn a 4GP spectrum library into a bunch of ASCII files with one spectrum tabulated in each file. Useful for exporting spectra for analysis in other tools.

`import_grids` -- A pair of tools for importing spectra from FITS files that IWG7 have wanted to import. In practice, you'll need to modify these scripts to read data from whatever data format you need, but the scripts should demonstrate how to import the spectra into 4GP.

`rearrange_libraries` -- The script in here is used to move spectra between spectrum libraries, or to contaminate spectra with a small fraction of light from another spectrum. Use this tool, for example, to extract a subsample of the spectra in one library, and export them into a new library. Or to merge the contents of two libraries into one.

`test_rv_determination` -- Test our very experimental RV determination code. Here be dragons. You probably don't want to try this.

#### Other directories

`src/lunarc` -- This is a bunch of scripts for running 4GP on our local supercomputer in Lund. It's probably unlikely to be very useful to you.
