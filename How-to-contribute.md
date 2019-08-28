# Structure of hBayesDM repo

The hBayesDM repository includes two interfaces provided for users - R & Python. (Stored in their respective subdirectories as shown below.)
```
 hBayesDM/
 ├── R/
 └── Python/
```

Contributing to hBayesDM means you'll be committing files to several locations within the repository. To get started, please review the overall workflow below, then refer to the corresponding Wiki for adding new models and/or tasks.


# Overall workflow of contributing to hBayesDM

## 1. Fork the repo

Currently, we restrict push access to members of [CCS-Lab](https://ccs-lab.github.io/) only. So to contribute to hBayesDM, you will need to fork the repo, make changes, then put in a pull request.

Go to the main page of the hBayesDM repository, and click the `Fork` button at the top-right corner.

## 2. Clone your forked repo

###### *You may need to [download Git](https://git-scm.com/downloads), if it is your first time and you are on Windows.*

Open the terminal on your machine, and move to the directory location where you want to clone the repo.

###### *But how..?! Here are links to some basic terminal commands for [Windows](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands) / [Linux & Mac](https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners).*

Run the following command to clone your forked repo:
```
git clone https://github.com/<your-github-account-here>/hBayesDM.git
                             # ↑
```
Ex)
```sh
git clone https://github.com/dlemfh/hBayesDM.git
                             # ↑
```

Finally, use the `cd` command to enter into the (cloned) repo directory.
```
cd hBayesDM
```

## 3. Create a new branch

Create a new branch for you to work on, inside your forked repository.

The hBayesDM development process follows the Git Flow model by Vincent Driessen (["A successful Git branching model"](https://nvie.com/posts/a-successful-git-branching-model/)), as do many other repositories including [stan-dev/stan](https://github.com/stan-dev/stan/wiki/Dev:-Git-Process).

If you don't read anything else, please remember the following when working on new features:
- **Never** push directly into `develop` or `master` branches.
- When creating a new branch, **branch out from `develop`** and adhere to the naming convention: `feature/<some-descriptive-name>`. (E.g. `feature/add-new-gng-model`)

Run the following command to create a new branch:
```
git checkout -b <name-of-new-branch> <where-to-branch-out-from>
#               ↑                    ↑
```
Ex)
```sh
git checkout -b feature/add-new-gng-model develop
#               ↑ Name of new branch      ↑ Where to branch out from
```

## 4. Add new model

See the corresponding Wiki for either *adding a new model to an existing task* or *adding a new model and task altogether*.

## 5. Make a pull request