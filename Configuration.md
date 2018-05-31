_Modifying the configuration class to extend/simplify/etc. CyMiniAna_

The configuration class is responsible for setting all of the runtime options that the user wants to declare.
Here, you can find the [header](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/configuration.h) and [source](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/configuration.cxx).
All options are declared using the configuration file provided to CyMiniAna at runtime, see for example `config/cmaConfig.txt`.  _NB: If options aren't provided in the configuration text file, default values loaded from the configuration class header will be used.  Default values are maintained [here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/configuration.h#L235-L272)_

The `run` macro is responsible for steering the CyMiniAna process based on options set in the configuration.  Thus, the first task of `run` is to create a configuration object and give it the text file to set all of the options, as done [here](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L60-L62).  
The configuration object is then used to set different values and passed to the different classes within CyMiniAna, e.g., 
[eventSelection](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L94),
[Event](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L222),
[histogrammer](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L175),
[miniTree](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L199), etc.  
In this way, options set at the start of the program can persist throughout the process.


## Example : Extend the configuration

To modify options, you will need to examine the header and source files for the configuration class and add/remove the appropriate information.  
As an example, let's consider adding an option to identify if a file is from the `SingleElectron` dataset.

### 1. Add options to configuration header
Try to add the options in areas of the file with similar configurations.  In this scenario we will add a boolean member variable `m_isSingleElectron` to the header near line [133](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/configuration.h#L133):
```
    // type of file(s)
    bool m_isMC;
    bool m_isSingleElectron;   // new option
```

Similarly, we will add a function to return this information to user near line [33](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/interface/configuration.h#L33):

```
    // Type of File(s) being processed
    virtual bool isMC() {return m_isMC;}                   // must call "inspectFile(file)" or "isMC(file)" first!
    bool isSingleElectron() {return m_isSingleElectron;}   // must call "inspectFile(file)" before this one!
```

### 2. Update the source file
Once our options are declared in the header, let's modify the source file to set the member variable `m_isSingleElectron`.
In the [constructor](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/configuration.cxx#L21), let's initialize the member variable to `false`:
```
  m_isMC(false),
  m_isSingleElectron(false),
```
And the value will be set in the `inspectFile()` [function](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/configuration.cxx#L348) (along with the other member variables that determine what kind of sample is being processed), specifically near where `m_isMC` is [defined](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/configuration.cxx#L372):

```
    m_isSingleElectron = m_sample.primaryDataset.find("SingleElectron")==0;  // our new value!
    bool isData = m_isSingleElectron || m_sample.primaryDataset.find("SingleMuon")==0 || m_sample.primaryDataset.find("JetHT")==0;  // use our new value here to avoid duplicate checks on the primary dataset
    m_isMC = !isData;
```

### 3. Check & Implement

Once this is complete, you will need to compile your code & test it to confirm that it works.  NB: the compilation will take a while because many classes use the configuration objects, so they will be recompiled with the configuration header is modified.

# Questions or Comments
Contact the author
