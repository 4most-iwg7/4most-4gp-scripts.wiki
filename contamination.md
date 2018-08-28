# Adding contamination to spectra

The script `src/scripts/rearrange_libraries/rearrange.py` is a general purpose tool for selecting subsets of stars from
spectrum libraries, and adding contamination to spectra. Running this script without any command-line arguments will
list the complete set of options that this script takes:

```
  --input-library INPUT_LIBRARY
                        The name of the spectrum library(s) we are to read
                        input spectra from. A subset of the stars in the input
                        library may optionally be selected by suffixing its
                        name with a comma-separated list of constraints in []
                        brackets. Use the syntax my_library[Teff=3000] to
                        demand equality, or [0<[Fe/H]<0.2] to specify a range.
                        We do not currently support other operators like
                        [Teff>5000], but such ranges are easy to recast is a
                        range, e.g. [5000<Teff<9999]. Multiple inputs can be
                        specified on one command line to merge libraries.
  --output-library OUTPUT_LIBRARY
                        The name of the spectrum library we are to feed output
                        into. Multiple output destinations can be specified on
                        one command line, in which case the --output-fraction
                        setting should be used to randomly direct spectra into
                        the various destinations with specified probabilities.
  --workspace WORKSPACE
                        Directory where we expect to find (and create)
                        spectrum libraries.
  --contamination-library CONTAMINATION_LIBRARY
                        Contaminate output spectra with a randomly chosen
                        spectrum from this library. A subset of the stars in
                        the input library may optionally be selected by
                        suffixing its name with a comma-separated list of
                        constraints in [] brackets. Use the syntax
                        my_library[Teff=3000] to demand equality, or
                        [0<[Fe/H]<0.2] to specify a range. We do not currently
                        support other operators like [Teff>5000], but such
                        ranges are easy to recast is a range, e.g.
                        [5000<Teff<9999]. Multiple contamination libraries can
                        be specified, in which case a contaminating source is
                        picked at random from one of the libraries.
  --contamination-fraction CONTAMINATION_FRACTION
                        The fraction of photons which should come from
                        contaminating sources. Multiple values can be
                        specified on one command line, in which case each
                        input spectrum turns into multiple output spectra,
                        contaminated with each contamination fraction in turn.
                        Default is zero.
  --output-fraction OUTPUT_FRACTION
                        If multiple output libraries are specified, the input
                        spectra are randomly split between them. Specify the
                        fraction to end up in each output library.
  --create              Create a clean spectrum library to feed output spectra
                        into. Will throw an error if a spectrum library
                        already exists with the same name.
  --no-create           Do not create a clean spectrum library to feed output
                        spectra into.
  --log-file LOG_TO     Specify a log file where we log our progress.

```


#### Examples

1. The following example, extracts only the spectra at SNR/pixel=50 from a library, and outputs these spectra into a new
spectrum library:

```
python2.7 rearrange.py --input-library 4fs_galah_lrs[SNR=50] \
                       --output-library 4fs_galah_lrs_50only
```

2. This example randomly splits the stars in a spectrum library into two smaller spectrum libraries, with 75% of the
stars going into the first, and 25% going into the second. If each star is repeated at multiple SNR values, for
example, the script will intelligently ensure that all of the versions of each star's spectrum end up in the same
destination library:

```
python2.7 rearrange.py --input-library 4fs_demo_stars_lrs[SNR=100] \
                       --output-library tmp_sample_A_lrs \
                       --output-library tmp_sample_B_lrs \
                       --output-fraction 0.75 --output-fraction 0.25

```

3. The following command takes all the stars in a library, and adds 10% contamination with a solar spectrum. This relies
upon the spectrum library `demo_stars` having a spectrum with the metadata field `Starname` set to `Sun`.

```
python2.7 rearrange.py --input-library 4fs_ahm2017_sample_lrs \
                       --contamination-library demo_stars[Starname=Sun] \
                       --contamination-fraction 0.1 \
                       --output-library contaminated_lrs
```

4. The following example combines these various functionalities. It takes all the stars with SNR/pixel=100, and
randomly puts 25% of them in one output library, and 75% in another. It also replaces 10% of the flux in each spectrum
with a solar spectrum.

```
python2.7 rearrange.py --input-library 4fs_ahm2017_sample_lrs[SNR=100] \
                       --contamination-library demo_stars[Starname=Sun] \
                       --contamination-fraction 0.1 \
                       --output-library tmp_ges_dwarf_A_lrs \
                       --output-library tmp_ges_dwarf_B_lrs \
                       --output-fraction 0.25 --output-fraction 0.75
```
