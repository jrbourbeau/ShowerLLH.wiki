There are X steps in building log-probability tables:

1. Create and save LLH histogram bins
2. Create IceTop search grid  
3. Add simulation events to the appropriate LLH histogram bin
4. Normalize the LLH histogram from counts to log-probabilities 


The necessary scripts used to build the LLH tables are located in the `makeTables/` directory of the ShowerLLH_scripts. The first step is to build and store the various different LLH bin types that can be used (e.g. standard bins, nozenith bins, and logdist bins). This can be done via `./MakeBins.py` . If you look in your resource directory, you should now have a file ShowerLLH_bins.npy containing the various LLH bin types.

The next step is to create the the IceTop search grid. Run `MakeGrid.py` with the appropriate command-line options. _NOTE:_ If this is your first time running `MakeGrid.py`, you must use the option `--newGCD`. This will create a file `tankpos.npy` in your resource directory that is needed to create the IceTop search grid. So, if this is your first time creating the grid, you might type 
```
./MakeGrid.py --newGCD -c IT73
```