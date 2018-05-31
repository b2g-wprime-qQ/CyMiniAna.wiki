Writing new/modified/cloned TTrees to output file in CyMiniAna 
is performed using the `miniTree` 
[class](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/miniTree.cxx).  
By default, the original tree structure is cloned into the output file.  However, you do have the option of creating new branches or disabling existing branches.

## Setup
The steering macro `bin/run.cxx` is responsible for building the miniTree class, initializing the output TTree, and calling relevant member functions:
- creating [instance](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L199)
- [initializing](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L209) the TTree
- [filling](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L263) the TTree with information
- [cleaning-up](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/bin/run.cxx#L274) any extra bits

## Cloning
In the simplest setup, the input TTree is cloned into the output file for events that pass your selection.  
To achieve this, the Event class is passed to the miniTree class and the branch values are loaded and then saved in this [function](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/miniTree.cxx#L76).

## Enabling New Branches
To [create](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/miniTree.cxx#L45) new branches, you will need to extend the current function `createBranches()` to have the TTree add new branches:
```
m_ttree->Branch( name, &m_variable, (name+type).c_str() ); // new branch
```
where `name` is a string that will be used to access the information in the output root file, `m_variable` is the member variable of the miniTree class used to hold information for this branch in each event, and `type` is a string that represents the data type, e.g., `/F` for floats.

## Disabling Existing Branches
To [disable](https://github.com/b2g-wprime-qQ/CyMiniAna/blob/master/src/miniTree.cxx#L68) existing branches, simply add an extra call in the `disableBranches()` function:
```
m_ttree->SetBranchStatus(branch, 0);
```
where `branch` is the string representing the branch you wish to disable.

# Questions or Comments
Contact the author