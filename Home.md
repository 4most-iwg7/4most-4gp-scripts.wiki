# Introduction to 4most-4gp-scripts

The python scripts in this repository demonstrate how to use the modules provided by
[4most-4gp](https://github.com/dcf21/4most-4gp).

To see how to do a particular task, select the relevant page of this Wiki from the sidebar on the right hand side.

The code within the git repository are arranged as follows:

`degrade_spectra` -- Functions for taking high-resolution synthetic spectra, and making mock 4MOST observations from them. This is conventionally done using 4FS, which contains the best description of 4MOST's instrumental characteristics. However, there are also functions for adding simple Gaussian noise, etc.

`docs` -- Reports that IWG7 have published on the development of 4GP.

`do_everything.sh` -- This is a shell script that contains lots of commands IWG7 have used to do tests. If you're wondering what command line arguments to pass to a script, this may provide you with some inspiration...

`export_spectra` -- Turn a 4GP spectrum library into a bunch of ASCII files with one spectrum tabulated in each file. Useful for exporting spectra for analysis in other tools.

`import_grids` -- A pair of tools for importing spectra from FITS files that IWG7 have wanted to import. In practice, you'll need to modify these scripts to read data from whatever data format you need, but the scripts should demonstrate how to import the spectra into 4GP.

`lunarc` -- This is a bunch of scripts for running 4GP on our local supercomputer in Lund. It's probably unlikely to be very useful to you.

`output_data`, `output_plots` -- These directories are the default location where we store scientific results and plots as they get created. Note that spectrum libraries themselves go in `workspace`.

`rearrange_libraries` -- The script in here is used to move spectra between spectrum libraries, or to contaminate spectra with a small fraction of light from another spectrum. Use this tool, for example, to extract a subsample of the spectra in one library, and export them into a new library. Or to merge the contents of two libraries into one.

`synthesize_grids` -- The scripts in here synthesise spectra using Turbospectrum.

`test_cannon_degraded_spec` -- Run the Cannon on a library of training objects, and a library of test objects.

`test_rv_determination` -- Test our very experimental RV determination code. Here be dragons. You probably don't want to try this.

`update_everything.sh` -- A helpful code for quickly installing all the 4GP python modules into a python virtual environment

`visualisation` -- Scripts for producing scientific plots of the output of the scripts above.

`workspace` -- This is the directory where all our spectrum libraries get stored by default.
