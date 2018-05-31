Make histograms using the ROOT [TH1](https://root.cern.ch/doc/master/classTH1.html) class.  
The interface between CyMiniAna and TH1 occurs in the `histogrammer` class: 
[source](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx), 
[header](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/histogrammer.h).

## Setup

The steering macro `bin/run.cxx` is responsible for building the histogrammer class, initializing the TH1, and calling relevant member functions:
- create an [instance](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L175)
- [initialize](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L178) histograms (if the configuration dictates it!)
- [fill](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L264) histograms
- add [overflow/underflow](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L278) <- this isn't completely necessary as you can access the overflow/underflow offline

## Modification & Extension

Define the histograms that you want to plot using the `bookHists()` 
[function](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx#L130).  
The name (a `std::string`) that you want to use to identify the histogram within the class will also be the name of the TH1 in the output file.  TH1D, TH2D, and TH3D are all supported.  The class is written in a modular way that supports standard inheritance techniques, see for example the 
`histogrammer4ML` [class](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer4ML.cxx).  
_NB: CyMiniAna adds a leading `h_` to the name of histograms to easily identify them in the output file. Thus, if you name your histogram `el_pt`, in the output file it will show up as `h_el_pt`._

If you want to add a new histogram, you simply need to add an extra call to 
`void histogrammer::bookHists( std::string name )`, using the `init_hist()` method, 
and a corresponding call to 
`void histogrammer::fill( const std::string& name, Event& event, double event_weight)`, using the `fill()` method.  

For example:  
In `bookHists(std::string name)`, add a call:  
```
init_hist("jet2_pt_"+name, 20,0,200);  // example pt histogram of the 3rd-leading pT jet
```
The string used to identify the histogram `"jet2_pt_"+name` includes the extra `+_name` to distinguish histograms that are made for different event selections and instances of the histogrammer class (so you can initialize multiple instances for your particular use and the histograms won't conflict with each other).  The member variable `m_name` is defined 
[here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx#L20)
and the relevant calls that use the `m_name` variable and the selection are made 
[here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx#L108)
and 
[here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/histogrammer.cxx#L314).  
Additionally, add in `fill(const std::string& name, Event& event, double event_weight)`:
```
// get the pT of interest
Jet jet2 = jets.at(2);
// fill the values
fill("jet2_pt_"+name, jet2.p4.Pt(), event_weight);  // fill the values. Use the same string ID as bookHists()!
```

Please note: Existing code for creating/filling histograms adds checks like:
```
    if (m_useJets){
        cma::DEBUG("HISTOGRAMMER : Fill small-R jets");
        fill("n_btags_"+name, event.btag_jets().size(), event_weight );
        fill("n_jets_"+name, jets.size(), event_weight );
```
to reduce resource usage (only create & fill histograms you want) and adds error protection so that you don't have to modify this class each time you change some configuration, e.g., run with or without AK8 jets.  
It is strongly recommended that you follow the existing structure of the histogrammer class & use similar calls to it outlined in `bin/run.cxx`.

## Comments or Questions

Contact the author.