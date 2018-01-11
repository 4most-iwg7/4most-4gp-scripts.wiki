# Adding noise to spectra

The recommended way to insert noise into spectra is using 4FS, which is wrapped by the `cannon_fourfs`
module of 4GP.

However, there are also some simple methods for adding other kinds of noise -- curently only Gaussian noise is supported. See
the script `degrade_spectra/degrade_library_with_gaussian.py` for an example where this is done.