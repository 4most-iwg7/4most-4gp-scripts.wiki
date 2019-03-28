# Installing 4most-4gp-scripts

Before installing the scripts in this repository, you must have installed the Python modules
contained in the [4most-4gp](https://github.com/dcf21/4most-4gp)
repository. If you have not already done this, you should read the associated
[wiki pages](https://github.com/dcf21/4most-4gp/wiki).

Once you have done this, you should check out the contents of this repository using the command:

```bash
git clone https://github.com/4most-iwg7/4most-4gp-scripts.git
```

### Installation paths

When you install `4most-4gp-scripts`, many of the scripts need to be able to locate tools such as Turbospectrum and 4FS
which you installed as part of the 4GP installation process, and which they depend upon.

By far the simplest approach is if you install `4most-4gp-scripts` alongside all the tools in the same directory
where you keep your working copy of `4most-4gp`. Thus, after installing various tools, this directory might look
as follows:

```bash
dcf21@astrolabe:~/iwg7_pipeline$ ls
4most-4gp                  downloads         idl_packages    rvspecfit
4most-4gp-scripts          forwardModelling  interpol_marcs  sme
4most-iwg7-pipeline-tests  fromBengt         OpSys           TheCannon
4MOST_testspectra          fromKeith         pepsi           turbospectrum-15.1
AnniesLasso                hot_stars         pyphot          virtualenv
```

This is the default place where 4GP looks to find each tool, and if they are installed in this way then you will not
need to explicitly tell it where to look.

You are permitted to install these tools in a different location, but then you will need to pass configuration
parameters to a number of 4GP's modules (usually called `binary_path`) to tell it where to find each tool.
