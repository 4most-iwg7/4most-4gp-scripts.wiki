# Standard training and test spectra

You can download the training and test sets of spectra that we have used for IWG7 tests here:

<http://www.astro.lu.se/~ross/4GP/>

The spectrum libraries available are as follows:

#### Training spectra

The spectrum libraries below contain the training sample of 3,052 spectra, which are a randomly selected 25% of the GALAH DR2 training set.

* **galah_training_sample_4fs_hrs.tar.gz** - Mock observations of the training spectra at SNR/pixel = 250 using 4MOST HRS, as simulated using 4FS.

* **galah_training_sample_4fs_lrs.tar.gz** - Mock observations of the training spectra at SNR/pixel = 250 using 4MOST LRS, as simulated using 4FS.

* **galah_training_sample_turbospec.tar.gz** - The high-resolution synthetic spectra, created using Turbospectrum, from which the libraries above were generated.

#### Test spectra

The spectrum libraries below contain the training sample of 9,574 spectra, which are a randomly selected 75% of the GALAH DR2 training set.

* **galah_test_sample_4fs_hrs_50only.tar.gz** - Mock observations of the test spectra at SNR/pixel = 50 using 4MOST HRS, as simulated using 4FS.

* **galah_test_sample_4fs_lrs_50only.tar.gz** - Mock observations of the test spectra at SNR/pixel = 50 using 4MOST LRS, as simulated using 4FS.

* **galah_test_sample_4fs_hrs.tar.gz** - Mock observations of the test spectra at many different SNR values using 4MOST HRS, as simulated using 4FS.

* **galah_test_sample_4fs_lrs.tar.gz** - Mock observations of the test spectra at many different SNR values using 4MOST LRS, as simulated using 4FS.

* **galah_test_sample_turbospec.tar.gz** - The high-resolution synthetic spectra, created using Turbospectrum, from which the libraries above were generated.

#### PEPSI test spectra

The following spectrum libraries contain the PEPSI observations of the Gaia benchmark stars, used as alternative test objects.

* **pepsi_original.tar.gz** - The original PEPSI spectra. Note that it is not possible to pass these to 4FS as they stand, because 4FS requires input spectra to be sampled as a fixed wavelength stride, which these are not.

* **pepsi_resampled.tar.gz** - The original PEPSI spectra, resampled onto a fixed wavelength stride, for use with 4FS.

* **pepsi_4fs_hrs.tar.gz** - Mock observations of the PEPSI spectra at SNR/pixel = 50 using 4MOST HRS, as simulated using 4FS.

* **pepsi_4fs_lrs.tar.gz** - Mock observations of the PEPSI spectra at SNR/pixel = 50 using 4MOST LRS, as simulated using 4FS.

