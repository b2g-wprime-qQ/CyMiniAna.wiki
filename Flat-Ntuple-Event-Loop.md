The following sections describes the steps needed to run an event-loop
analysis using flat ntuples as input.  

A single configuration file, e.g., `config/cmaConfig.txt`, sets the options
provided by the user to direct the program.  These options are listed here:


Option | About
------ | ------
NEvents       | number of events to process (a number < 0 defaults to 'ALL' events)
useJets       | use small-r jets in analysis (default `true`)
useLeptons    | use leptons in analysis (default `true`)
useLargeRJets | use large-R jets in analysis (default `false`)
useNeutrinos  | use neutrinos in analysis (default `true`)
useTruth      | use & save truth information related to truth objects, e.g., jets (default `false`)
useDNN        | use DNN in analysis
useWprime     | use Wprime and VLQ variables
neutrinoReco  | reconstruct the neutrino solutions
wprimeReco    | reconstruct the Wprime and VLQ
DNNtraining   | Prepare inputs for DNN to do training
DNNinference  | Calculate the DNN value (default `false`; if `false`, grab value from TTree)
jet_btag_wkpt | working point for jet b-tagging (from ATLAS, might be applicable in CMS)
makeTTree     | generate a new root file(s) based on some selection from existing root file(s) (`true` or `false`)
makeHistograms   | generate histograms of some variables (with or without a selection) from existing root files (`true` or `false`)
makeEfficiencies | generate efficiency curves (with or without a selection) from existing root files (`true` or `false`)
calcWeightSystematics | Calculate the systematics associated with scale factors (e.g., b-tagging) (`true` or `false`)
weightSystematicsFile       | File containing the names of systematics stored as weights in `nominal` tree
weightVectorSystematicsFile | File containing the names of systematics stored as vectors of weights in `nominal` tree
input_selection | level of selection applied to input files (Raw files may have different branches than files already processed by CyMiniAna) (`true` or `false`)
selection   | name for the level of selection to apply (used in `Root/eventSelection.cxx`)
output_path | path for where to store the output
cutsfile    | text file that lists cuts' names and values (this is *not* used to apply cuts right now, just get the cut names for the cutflow histogram)
treenames   | the names of TTrees to process (e.g., "nominal", others for systematic uncertainties)
inputfile   | text file that lists all of the root files to process
sumWeightsFiles | text file that lists all of the files needed to calculate sum of weights (monte carlo files only)
verboseLevel    | level to set the amount of `std::cout` statements to the console (options: DEBUG,INFO,WARNING,ERROR)
customFileEnding | Add a string to the end of filename for output files (uniquely identify outputs)
dnn_file         | The `*.json` file that contains DNN information for `lwtnn` tool (default `config/keras_DNN_dummy.json` -- not updated with real info)


If these options aren't specified in the configuration file, 
default values will be chosen from `interface/configuration.h`.  
_Please check the configuration class header for other options.  It is updated more frequently than this._


### Event Loop

The c++-based framework within CyMiniAna builds the `Event` for each entry in the ROOT file.
Physics objects (leptons, jets, etc.) are defined as structs within the framework (`interface/physicsObjects.h`).
The `Event` object is passed to other classes (`histogrammer`, `efficiency`, etc.) that need the information.  
Classes for kinematic reconstruction should be called from the `Event` class, passed structs of necessary information, then return the respective object back to the `Event` class.

Running macros, to perform the event loop, are stored in the `bin/` directory.

Setup `config/cmaConfig.txt` (or your custom configuration file) and ensure any and 
all text files are also setup correctly, e.g., text file that points to the list of
root files you would like to process.  
To run the event selection code:

```shell
$ run config/cmaConfig.txt
```

#### Analysis Flow

1. The steering macro (see `bin/`) first initializes and sets the configurations
    - Declare objects that are 'global' to all files being processed
2. File loop
    - Prepare output that is file-specific
        - Initialize output file, cutflow histograms, and phyefficiencies, and histograms o etc.
3. TTree loop (for input files that have physics information in multiple TTrees)
    - Declare objects that are 'global' to all events in the tree:
        - `Event` object
        - output ttree
        - histograms & efficiencies
4. Event Loop
    - Build the `Event` object (jets, leptons, etc. for a given event)
    - Apply a selection (if needed)
    - Save information to TTree, histograms, or efficiencies. 


Different classes are used to achieve this, 
and each one can be modified or extended by the user (feel free to inherit from these classes!).

Class     | About
--------- | ---------
configuration  | Class that contains all information for organization.  Multiple functions that return basic information as well
efficiency     | Class for generating efficiency curves (interface between TEfficiency and CyMiniAna)
Event          | Class that contains all of the information from the event -> loads information from TTree and re-organizes information into structs & functions, calculates weights, etc.
eventSelectionFlatNtuple | Class to apply custom event selection (defined by user)
histogrammerFlatNtuple   | Class for generating histograms (interface between TH1/TH2 and CyMiniAna)
miniTree       | Class for writing & filling new ttree to output file
tools          | Collection of functions for doing simple tasks common to different aspects of CyMiniAna


If you add directories to the framework, ensure they will be compiled by checking `BuildFile.xml` and `bin/BuildFile.xml`.  
If there are issues, it may necessary to clean the directory and re-compile everything: `scram b clean`
