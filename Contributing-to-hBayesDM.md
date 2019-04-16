# Structure of hBayesDM & related repositories

We provide two interfaces to users of `hBayesDM` - the R & python packages.
```
                                       USER
                       ┌────────────────┴─────────────────┐
                hBayesDM                                  hBayesDM-py
                       │                                  │
                       ├───────── hBayesDM-models ────────┤
                       │                │                 │
                       └────────────────┼─────────────────┘
                                       DEVs
```

Common files (like Stan code, example data, etc.) are gathered in a separate repo (`hBayesDM-models`), and linked as submodules to `hBayesDM` & `hBayesDM-py`.

Currently, we're trying very hard to ease the process of contributing to hBayesDM (e.g., a lot of the file-writing is now automated). To contribute a new model to hBayesDM, please review the overall workflow below and refer to the corresponding Wiki for adding new models and/or tasks.


# Overall workflow of contributing to hBayesDM

### 1. Fork the repo(s)

Currently, we restrict push access to collaborators only. To contribute to hBayesDM you will need to fork the repo, make changes, then put in a pull request.

Adding a new model to hBayesDM means you'll eventually be committing (new) Stan, R & python files to each respective repository. (Don't worry! You'll only actually be *writing* just a fraction of them, as the rest can be auto-generated through scripts that we provide.) So you may want to go ahead and fork all three repos! [`hBayesDM`](https://github.com/CCS-Lab/hBayesDM), [`hBayesDM-py`](https://github.com/CCS-Lab/hBayesDM-py), [`hBayesDM-models`](https://github.com/CCS-Lab/hBayesDM-models)

### 2. Clone your forked repo

### 3. Create a new branch

### 4. Add new model

### 5. Make a pull request
