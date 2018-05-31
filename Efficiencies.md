Make custom efficiency curves using the ROOT [TEfficiency](https://root.cern.ch/doc/master/classTEfficiency.html) class.  
The interface between CyMiniAna and TEfficiencies occurs in the `efficiency` class: 
[source](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/efficiency.cxx), 
[header](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/efficiency.h).

## Setup

The steering macro `bin/run.cxx` is responsible for building the efficiency class and initializing the TEfficiencies, as done [here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L176).

## Modification & Extension

Define the efficiencies that you want to plot using the `bookEffs()` [function](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/efficiency.cxx#L26).  The name (a `std::string`) that you want to use to identify the efficiency within the class will also be the name of the TEfficiency in the output file.

If you want to add a new efficiency curve, you simply need to add an extra call to 
`void efficiency::bookEffs( TFile& outputFile )` 
and a corresponding call to 
`void efficiency::fill( Event &event, const std::vector<unsigned int>& evtsel_decisions )`.  

For example:  
In `bookEffs()`, add a call:  
```
init_eff("trigger", 20,0,200);  // example trigger efficiency curve versus pt
```

and in `fill()`, add:
```
float weight = event.nominal_weight();  // use weights, or set this to 1
// get the pT of interest (lepton pt -- just an example)
Lepton lep = event.leptons().at(0);
float pt = lep.p4.Pt();
// trigger decision
bool pass = 1;   // access trigger decision from Event
// fill the values
fill("trigger", pt, pass, weight);  // fill the values. Use the same string ID as bookEffs()!
```

## Comments or Questions

Contact the author.