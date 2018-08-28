# Visualising results

The `src/scripts/visualisation` directory contains scripts for plotting up scientific results from 4GP.

Two scripts are of particular interest:

* `src/scripts/visualisation/stellar_parameters/plot_everything.py`

This takes all of the spectrum libraries you have in
`4most-4gp-scripts/workspace/`, and plots histograms and HR diagrams of the
stellar parameters of the stars in them.

* `src/scripts/visualisation/cannon_performance/plot_everything.py`

This takes the output from all of the Cannon runs that you have stored in
`output_data/cannon` (the standard location for storing them), and plots
histograms and HR diagrams of the Cannon's performance for each object.

This may produce some warning messages because it will try to plot
the results of some tests that you will not have run. You can safely ignore these.

