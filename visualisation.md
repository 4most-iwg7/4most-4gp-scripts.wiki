# Visualising results

The `visualisation` directory contains scripts for plotting up scientific results from 4GP.

Two scripts are of particular interest:

* `visualisation/stellar_parameters/plot_everything.sh`

This takes all of the spectrum libraries you have in `4most-4go-scripts/workspace/`, and plots
histograms and HR diagrams of the stellar parameters of the stars in them.

* `visualisation/cannon_performance/plot_everything.sh`

This takes the output from all of the Cannon runs that you have stored in `output_data/cannon` (the standard location for storing them),
and plots histograms and HR diagrams of the Cannon's performance for each object.