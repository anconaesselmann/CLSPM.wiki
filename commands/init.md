# init

The `init` command generates an [spmfile](spmfile) inside the project directory. [spmfile](spmfile)s determine which packages get added to the project when the [install](install) command is run.


## Options explained

### `--dependency`

TODO: add explanation

<br>

### `--csv`

TODO: add explanation

<br>

### `--spm-file`

The path for the `spmfile` to be generated can be passed is. Instead of generating the file at the project's root it will be generated at the given location. `spmfile`s that are located outside of the project's root directory can be used with the `install` command by providing the same `--spm-file` option.

Why might you want to use this feature:
- Keeping the spmfile out of the repository
- Generating alternative spmfiles to quickly switch many dependencies to alternative ones (e.g for switching multiple inter-dependent dependencies to use local implementations or to test out updated versions of dependencies)

<br>

### `--test-targets`

By default `init` will generate an `spmfile` without test targets. Passing in `--test-targets` will create target entries for all test targets.

<br>

### `--force`

`init` will not run if an `spmfile` is already present. To replace an existing `spmfile` and force the running of `init` pass in `--force`. To simply add dependencies call [add](add) instead.

<br>

### `--global-dependencies`

TODO: add explanation

<br>