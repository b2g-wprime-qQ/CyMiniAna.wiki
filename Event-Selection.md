To apply an event selection to a root file before save a new TTree, histogram(s), and/or efficiencies, CyMiniAna uses a dedicated class `eventSelection`, 
[source](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx)
and
[header](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/eventSelection.h).

## Setup

In the steering macro `bin/run.cxx`, the event selection class is 
[initialized](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L86-L100)
in a vector so that multiple selections can be processed at the same time, e.g., muon+jets and electron+jets.  
The kinds of event selections that you want to process are defined in the configuration file, e.g., `config/cmaConfig.txt`, using comma-separated values.  
Thus, to process multiple selections, you could write something like:
```
selection mujets,ejets
cutsfile config/cuts_mujets.txt,config/cuts_ejets.txt
```
And then CyMiniAna will handle splitting the entries by the comma and storing them in a vector.
**This vector will be used to identify which selections which successful or failed in other 
[classes](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L246-L255)**.  
_For example, the 
[miniTree class](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/miniTree.cxx#L87) 
uses this vector to add extra branches for each selection and save the decision and the 
[histogrammer class](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx#L313) 
uses this to save histograms only for the successful selections._

## Class Structure

The event selection class is structured to accept configuration arguments 
for what selection you want to apply and then determine which cutflow to 
[apply](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L44-L87).  
Additionally, the event selection class is responsible for creating the 
[cutflow histograms](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L102) 
that are saved to the output file (to measure acceptance/efficiencies).  
_NB: This can be extended to save general histograms from the histogrammer class if you want to plot distributions before & after a selection._  
The "cutsfile" that you specify in the configuration is only used to label the bins in the cutflow histograms.
The actual values are not used at this time -- this could be extended in the future such that the event selection class 'auto-generates' the selection code from the text file, rather than writing it yourself.  
Once the selection has been 
[identified](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L90),
it is then possible to 
[apply the selection](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L134).

## Applying a selection

To apply the selection, `bin/run.cxx` 
[calls](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L246-L255) 
the instance(s) of event selection.
The structure for `applySelection(...)` has been defined such that the selections are written in functions such that they can be pieced together in different selections (this may be more necessary as we define control/signal regions).  
Thus, the are multiple 
[member variables](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L159-L185)
defined for the different physics objects accessed from the `Event` class.  
After these are defined in the event selection class, they can be accessed in other functions for different selections.

## Modifying or Extending 

To modify or extend this class, you can easily add your own selections in 
[this](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/eventSelection.cxx#L205) function. 
Then, you can create your own function(s) to apply the explicit cuts that you want. 
I encourage you to use the functions that already exist if there is overlap between selections.

To apply multiple selections, it is recommended you create unique instances of the class, rather than creating one instance and trying to modify the `m_selection` member variable to do multiple selections at once -- I have concerns it would become difficult to disentangle which selections passed/failed (but if you have a good idea, please submit a PR!).

# Questions or Comments
Contact the author
