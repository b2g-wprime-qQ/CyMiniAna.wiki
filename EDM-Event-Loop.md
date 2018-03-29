# Processing EDM Ntuples from B2GAnaFW

To process the EDM ntuples generated with the B2GAnaFW into flat ntuples,
use the python configuration file `python/cma_cfg.py`.

```
cmsRun python/cma_cfg.py <options>
```

## Setup

### Python configurations

See python files that end in `*_cff.py` or `*_cfg.py`.

### C++ configurations

See `plugins/` and `src/`.

## Submit CRAB Jobs

A python file `python/submit-crab.py` is also setup to submit crab jobs
that run over the EDM ntuples and produce flat ntuples.

```
python python/submit-crab.py
```