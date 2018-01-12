# Adding contamination to spectra

Use the script `rearrange_libraries/rearrange.py` to add contamination to spectra.

For example, the following script takes all the stars in a library, and adds 10% contamination with a solar spectrum:

```aidl
python2.7 rearrange.py --input-library 4fs_ahm2017_sample_lrs \
                       --contamination-library demo_stars[Starname=Sun] \
                       --contamination-fraction 0.1 \
                       --output-library contaminated_lrs
```

The script can also filter spectrum libraries, and take random samples of stars from libraries. For example, the following takes all the stars with SNR/pixel=100, and randomly puts 25% of them in one output library, and 75% in another:

```aidl
python2.7 rearrange.py --input-library 4fs_ahm2017_sample_lrs \
                       --contamination-library demo_stars[Starname=Sun] \
                       --contamination-fraction 0.1 \
                       --output-library tmp_ges_dwarf_A_lrs \
                       --output-library tmp_ges_dwarf_B_lrs \
                       --output-fraction 0.25 --output-fraction 0.75
```
