Welcome to the CyMiniAna wiki!

The following pages describe how to run an analysis using CyMiniAna starting from flat ntuples (produced using [ttbarAC_skim](https://github.com/cms-ttbarAC/ttbarAC_skim)) and ending with histograms to make data/mc plots or inputs to the limit setting procedure.

This wiki contains different pages that describe the different classes in the CyMiniAna framework that can be modified or extended by the user.  

- [Configuration](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Configuration)
- [Event](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Event-Loop)
- [Event Selection](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Event-Selection)
- [Histogrammer](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Histograms)
- [Efficiency](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Efficiencies)
- [MiniTree](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/TTree)

Additionally, a page is dedicated to 
[making plots](https://github.com/b2g-wprime-qQ/CyMiniAna/wiki/Plotting) 
using the python package `hepPlotter`.

## Overview

The following sections describes the steps needed to run an event-loop
analysis using flat ntuples as input.  

A single configuration file, e.g., `config/cmaConfig.txt`, sets the options
provided by the user to direct the program.
If an option isn't specified in the configuration file, 
a default value will be chosen from `interface/configuration.h`.  
_Please check the configuration class header for the full list of available options. 
This may not be updated frequently enough._

### Event Loop

The c++-based framework within CyMiniAna builds the `Event` for each entry in the ROOT file.
Physics objects (leptons, jets, etc.) are defined as structs within the framework (`interface/physicsObjects.h`).
The `Event` object is passed to other classes (`histogrammer`, `miniTree`, etc.) that need the information.  
To keep the Event class from becoming too bloated, new classes should be created that handle tasks beyond loading information from the ROOT file, e.g., kinematic reconstruction. 
These should be instantiated in the `Event` class and passed structs of necessary information. 
Then, the external classes should return the respective information back to the `Event` class. 
In this way, the `Event` class holds all of the information relevant to the physics event, and is the only object used to access this information from other classes (`histogrammer`, `miniTree`, etc.).

To perform the event loop, the "steering macros" are stored in the `bin/` directory. 
The primary macro for this analysis is 
[bin/run.cxx](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx).

Setup `config/cmaConfig.txt` (or your custom configuration file) and ensure any and 
all text files are also setup correctly, i.e., the text file that points to the list of
root files you would like to process needs to exist and be properly filled!    
To run the framework (from the command line, there is no GUI):
```
run config/cmaConfig.txt
```

#### Analysis Flow

1. The steering macro (see `bin/`) first initializes and sets the configurations
    - Declare objects and set parameters that are 'global' to all files being processed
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


Different classes are used to achieve this flow, 
and each one can be modified or extended by the user (feel free to inherit from these classes!).

Class     | About
--------- | ---------
configuration  | Class that contains all information for organization.  Multiple functions that return basic information as well
efficiency     | Class for generating efficiency curves (interface between TEfficiency and CyMiniAna)
Event          | Class that contains all of the information from the event -> loads information from TTree and re-organizes information into structs & functions, calculates weights, etc.
eventSelection | Class to apply custom event selection (defined by user)
histogrammer   | Class for generating histograms (interface between TH1/TH2 and CyMiniAna)
miniTree       | Class for writing & filling new ttree to output file
tools          | Collection of functions for doing simple tasks common to different aspects of CyMiniAna


If you add directories or classes to the framework, ensure they will be compiled by checking `BuildFile.xml` and `bin/BuildFile.xml`.  
If there are issues, it may necessary to clean the directory and re-compile everything: `scram b clean`


# Questions or Comments
Please contact the author or create an issue/PR.