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

Common(shared) files (like Stan code, example data, etc.) are gathered in a separate repo (`hBayesDM-models`), and linked as submodules to `hBayesDM` & `hBayesDM-py`.

Currently, we're trying very hard to ease the process of contributing to hBayesDM (e.g., a lot of the file-writing is now automated through scripts). To contribute a new model to hBayesDM, please review the overall workflow written below and refer to the corresponding Wiki for adding new models and/or tasks.


# Overall workflow of contributing to hBayesDM

### 1. Fork the repo(s)

Currently, we restrict push access to collaborators only. To contribute to hBayesDM, you will need to go through the process of forking the repo, making changes, then putting in a pull request.

Adding a new model to hBayesDM means you'll eventually be adding new Stan, R & python files to each respective repository. So you might as well go ahead and fork all three repos! [`hBayesDM`](https://github.com/CCS-Lab/hBayesDM), [`hBayesDM-py`](https://github.com/CCS-Lab/hBayesDM-py), [`hBayesDM-models`](https://github.com/CCS-Lab/hBayesDM-models)

### 2. Clone your forked repo

### 3. Create a new branch

### 4. Add new model

### 5. Make a pull request
