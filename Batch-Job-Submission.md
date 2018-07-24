Submit jobs to the LPC condor batch system to run in parallel.  
The achieve this, the CMSSW directory is stored on eos as a tarball.  
The worker node can access this tarball, untar it, and then execute the code inside (as if you were running interactively).

## Setup

Ensure CyMiniAna is setup using the standard `setup.(c)sh` script.

The batch job submission is handled using a series of python scripts and classes.
For each input ROOT file that you wish to process, a single batch job will be created.

Script | Description
------ | -----------
python/submitBatchJobs.py | running script
python/batch/batchScripts.py | Templates for batch scripts
python/batch/batchSubmission.py | Writes & submits batch scripts, sets configuration, etc.


### Make tarball

Copy `config/tarCMSSW.csh` to one level above CMSSW:
```cp config/tarCMSSW.csh $CMSSW_BASE/..```

Tar the CMSSW directory and upload it to eos.
Before running the script, make sure all test ROOT files and plots have been removed from your repository to keep any large files excluded from the tarball (the tarball should be ~1-5 MB total).
```
cd $CMSSW_BASE/..
source tarCMSSW.csh # verbose output to show you what's happening
cd $CMSSW_BASE/src/Analysis/CyMiniAna
```

### Set configuration

Define the options for your batch jobs, see e.g., `config/batchConfig.txt`:

Option | About
------ | -----
date       | (default: today)
output_dir | (default: eos)
eos_path   | Path in EOS to store the output files (keep your files from different samples separate!)
subdir     | Directory that will store the batch scripts
eos_tarball_path | Path on EOS that points to the tarball (do NOT include the tarball name!)
files      | List of files (contained in a text file) to submit
executable | CyMiniAna executable (e.g., run)
test       | If True, this will only process one batch job
submit     | Actually submit the jobs, if False, only the scripts are made but no jobs submitted
verbose    | Print lots of output to the screen
config     | Standard config file for CyMiniAna (e.g., config/cmaConfig.txt)


The output will be stored on EOS -- no other options are configured at the moment.

**NOTES**
1. Because the input files all are named the same, it is recommended that the `eos_path` argument be unique for each sample type, e.g., for ttbar `eos_path /store/group/lpctlbsm/wprime-qQ/path/to/ttbar/` and wjets `eos_path /store/group/lpctlbsm/wprime-qQ/path/to/wjets/`.  
2. `subdir` is used for storing the batch scripts, please use the same name that you use in `eos_path`, e.g., `ttbar` for ttbar.  This keeps the scripts organized in case you need to re-test something later.  Also, the scripts won't overwrite each other and there will be <1000 in each directory (hopefully!).  
3. The `eos_tarball_path` does not need the name of the tarball, that will be accessed from the $CMSSW_VERSION environment variable.  It is recommended that this path and the `eos_path` are similar.


### Submit batch jobs

From CyMiniAna, run:
```python python/submitBatchJobs.py config/batchConfig.txt```

The condor log files will be stored under the `batch/` directory so that you can study the output for failed jobs or other unexpected outcomes.

# Question or Comments
Contact the author