# Standard training and test spectra

You can download the (now superseded) training and test sets of spectra that we have used for IWG7 tests here:

<http://www.astro.lu.se/~ross/4GP/>

The spectrum libraries marked as **sample** are used as training sets, and the libraries marked as **perturbed** are
used as test sets. The stellar parameters of these samples were drawn from the UVES GES catalogue.

Note that there are known issues with this test set which degrades performance (see our
[Development Report](https://github.com/dcf21/4most-4gp-scripts/tree/master/docs) from June 2018). We now use new
training and test sets, which are available on request. Note also that some of these files are quite large.

You will definitely need the file [4fs_ahm2017_sample_250only.tar.gz](http://www.astro.lu.se/~ross/4GP/4fs_ahm2017_sample_250only.tar.gz)
which contains our standard training set of stars.

The set of test stars is available in two versions. The smaller version
[4fs_ahm2017_perturbed_50only.tar.gz](http://www.astro.lu.se/~ross/4GP/4fs_ahm2017_perturbed_50only.tar.gz)
contains only spectra with SNR/pixel = 50. This expands to 7.7 GB of data.

The full test set includes spectra at nine different signal-to-noise ratios, and expands to 70 GB of data.
It is available here:
[4fs_ahm2017_perturbed.tar.gz](http://www.astro.lu.se/~ross/4GP/4fs_ahm2017_perturbed.tar.gz)