# 0. Outline

1. Common-files (`hBayesDM-models`):
    - Write Stan file
    - Write JSON file
    - Provide example data for the new task
2. R-related (`hBayesDM`):
    - Write R code for your new model
    - Write documentation
    - Add function to `plotting.R`
    - Run `roxygen2::roxygenize()`
3. Python-related (`hBayesDM-py`):
    - Write `preprocess_func` for the new task
    - Auto-generate python file

# 1. Common-files (`hBayesDM-models`)

## Provide example data for the new task

You only have to do this once per every new *task*, whereas Stan and JSON files need to be written for each new *model*.

# 2. R-related (`hBayesDM`)

In this section, you will create/update the necessary files for the R package - `hBayesDM`.

## Run `roxygen2::roxygenize()`

`roxygen2` helps developers with the petty details of maintaining an R package.  
Once you've completed all the steps up to now, run `roxygenize()` by one the following methods:

<details><summary>Using RStudio</summary>
<p>

*Open the hBayesDM project via the `hBayesDM.Rproj` file in the repo directory.*

```R
> roxygen2::roxygenize()
```
</p></details>

<details><summary>Using console-R</summary>
<p>

```sh
cd hBayesDM
R
# this opens console-R
```
*and then run:*
```
> roxygen2::roxygenize()
```
</p></details>

<details><summary>Directly from terminal</summary>

```sh
cd hBayesDM
R -e 'roxygen2::roxygenize()'
# opens & executes on one go
```
</p></details>

#### After running `roxygenize()` make sure that:
- `roxygenize()` has not returned any errors.
- The DESCRIPTION file has been updated to include your new model.
- The NAMESPACE file has been updated to include your new model.
- A new file `man/<your-model-name>.Rd` has been created.

The output messages from running `roxygenize()` will indicate each of these items.  
You can also check for the latter three using git operations on your terminal:
```
$ git status

Changes not staged for commit:

        modified:   DESCRIPTION
        modified:   NAMESPACE

Untracked files:

        man/<your-model-name>.Rd
```
```
$ git diff

# Shows modifications to edited files
```