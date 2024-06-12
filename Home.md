# CLSPM

## What is CLSPM?

CLSPM is a command-line application for managing [Swift Package Manager](https://www.swift.org/documentation/package-manager/) dependencies for Xcode projects.

## Why does CLSPM exist?

As of this writing there is no way to manage [SPM](https://www.swift.org/documentation/package-manager/) packages for Xcode projects through a command line interface. [CLSPM](https://github.com/anconaesselmann/CLSPM) grew out of a desire to be able to quickly [toggle](Toggle-Package-Sources) between local and remote packages, a need to quickly [spin up projects](Cross-Package-Dependency-Management) without having to manually add multiple packages, and a frustration with the tedium of working with Xcode projects that build [multiple targets](Multiple-Targets) that include different SPM packages.

<details>
	<summary>Expand for additional frustrations</summary>

When toggling between remote and local packages:

- Xcode can leave orphaned references to packages. (View [toggle package sources](Toggle-Package-Sources))

- Xcode introduces noise in `project.pbxproj` git-diffs by creating new IDs for the same package and by rearranging references of build-files and dependencies. (View [Consistent Target and Dependency IDs](Consistent-Ids))

</details>


## Quick-Start

I have:

- an existing project that already utilizes Swift Package Manager: 

     View the [existing project quickstart](https://medium.com/@dudeOnRock/workflow-improvements-to-building-modular-ios-macos-apps-using-spm-swift-package-manager-402116a01dfa)

- a new project or a project that has no Swift Package Manager dependencies yet:

    View the [new project quickstart](New-Project-Quick‐Start)

## Commands

### init

The [[init]] command generates an [spmfile](spmfile) inside the project directory. [spmfile](spmfile)s determine which packages get added to the project when the [install](install) command is run.

- [--dependency](init#--dependency)
- [--csv](init#--csv)
- [--spm-file](init#--spm-file)
- [--test-targets](init#--test-targets)
- [--force](init#--force)
- [--global-dependencies](init#--global-dependencies)

### install

The [[install]] command reads the project's [spmfile](spmfile) and modifies the project's `xcodeproj`.

- [--dependency](install#--dependency)
- [--spm-file](install#--spm-file)

### add

The [[add]] command adds new dependencies to the [spmfile](spmfile) and updates the project's `xcodeproj`.

- [--dependency](add#--dependency)

### reset

The [[reset]] command can be used to reset [config](config-File), [dependencies](dependencies) and [spmfile](spmfile) files.

- [--all](reset#--all)
- [--config](reset#--config)
- [--dependencies](reset#--dependencies)
- [--spmfile](reset#--spmfile)
- [--local](reset#--local)
- [--global](reset#--global)

## Example Workflows

- [Package development](Toggle-Package-Sources)
- [Firebase Crashlytics](Firebase-Crashlytics)

## Documentation

- [spmfile](spmfile)
- [dependencies file](dependencies-File)
- [config file](config-File)
