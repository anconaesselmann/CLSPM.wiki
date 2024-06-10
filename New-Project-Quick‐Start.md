You just started a project or you are about to add your first Swift package to an existing project.

Instead of [manually adding packages through the Xcode GUI](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app), `CLSPM` allows you add multiple packages at once.

## List the packages you want to use

In the project root directory call

```
clspm init --csv
```

this will create an empty file in which you can add your SPM packages in a comma-separated list.

If you have or expect to have multiple targets with different dependencies or if you would like to install packages for your test targets follow the quick-start guide for [multiple targets](Multi-Target-Quick-Start).