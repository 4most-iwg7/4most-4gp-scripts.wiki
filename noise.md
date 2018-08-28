# Adding noise to spectra

The recommended way to insert noise into spectra is using 4FS, which is wrapped by the `cannon_fourfs`
module of 4GP.

A convenient script which wraps this module into a command-line tool is
`src/scripts/degrade_spectra/degrade_library_with_4fs.py`. For some examples of how to call this script, see the shell
script `src/scripts/degrade_spectra/examples/examples_4fs.sh`.

#### Alternatives to 4FS

There is also a simple script for adding Gaussian noise to spectra without using 4FS:
`src/scripts/degrade_spectra/degrade_library_with_gaussian.py`.

#### Reddening spectra

The script `src/scripts/degrade_spectra/redden_library.py` can be used to redden spectra. See
`src/scripts/degrade_spectra/examples/examples_reddening.sh` for examples of its use.

#### Adding radial velocities to spectra

The script `src/scripts/degrade_spectra/degrade_library_with_rv.py` can be used to redden spectra. See
`src/scripts/degrade_spectra/examples/examples_withrv.sh` for examples of its use.
