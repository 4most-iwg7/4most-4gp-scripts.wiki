# Using 4GP to run 4FS

The script `src/scripts/degrade_spectra/degrade_library_with_4fs.py` is used to degrade spectra with 4FS.
The shell script `src/scripts/degrade_spectra/examples/examples_4fs.sh` includes some examples of how to use it.
For example:

```
python2.7 degrade_library_with_4fs.py --input-library turbospec_ahm2017_sample \
                                      --output-library-lrs 4fs_ahm2017_sample_lrs \
                                      --output-library-hrs 4fs_ahm2017_sample_hrs
```

Use the `--snr-list` command line argument to specify a comma-separated list of the SNRs (defined per pixel) you wish
to apply to each star.

The default list is `10,12,14,16,18,20,23,26,30,35,40,45,50,80,100,130,180,250`. This produces 18 copies of the
spectrum for each star, one at each SNR.

### Advanced settings

You can also set your own definitions of SNR. For example, this command creates different definitions of SNR
for every wavelength arm in LRS and HRS (there are three arms in each, so six definitions in total). This
command will then observe each star to the same nominal SNR in each wavelength arm (which is not at all how 4MOST will
observe, but demonstrates the flexibility that is available).

```
python2.7 degrade_library_with_4fs.py --input-library turbospec_apokasc \
                                      --output-library-lrs 4fs_apokasc_lrs_snrperband \
                                      --output-library-hrs 4fs_apokasc_hrs_snrperband \
                                      --snr-definition "BH,4130,4150" \
                                      --snr-definition "GH,5435,5455" \
                                      --snr-definition "RH,6435,6455" \
                                      --snr-definition "BL,4503,4523" \
                                      --snr-definition "GL,6170,6190" \
                                      --snr-definition "RL,8255,8275" \
                                      --snr-definitions-lrs "RL,GL,BL" \
                                      --snr-definitions-hrs "RH,GH,BH"
```
