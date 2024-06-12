You just started a project or you are about to add your first Swift package to an existing project.

Instead of [manually adding packages through the Xcode GUI](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app), `CLSPM` allows you add multiple packages at once.

## List the packages you want to use

In the project root directory call

```bash
clspm init --csv
```

this will create an empty file named `spmfile` in your project root directory. Here you can list your SPM packages. Go [here](init) for more details on `init`.

The `spmfile` for a project that will use [Google Analytics](https://firebase.google.com/docs/analytics) and [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics) for example would look like this:

```csv
FirebaseAnalytics, FirebaseCrashlytics
```

Note: If you have or expect to have multiple targets with different dependencies or if you would like to install packages for your test targets follow the quick-start guide for [multiple targets](Multi-Target-Quick-Start).

## Install the packages

To add or update packages listed inside the `spmfile` call:

```bash
clspm install
```

Since you have not used either dependency with `clspm` in the past you will be prompted to resolve both packages. If you are following along with the example, the url for both google packages is:

```
https://github.com/firebase/firebase-ios-sdk.git
```

## Where to go from here?

- If you create your own SPM packages you might want to learn how to quickly [Toggle local and remote](Toggle-Package-Sources) implementation of a package