## Testing with the examples

When doing development work on smart-mastering-core, there are two ways to test: 

1. Use the provided unit tests
2. Use your version in an application

To run the unit tests, [see the notes in the CONTRIBUTING.md file](https://github.com/marklogic-community/smart-mastering-core/blob/master/CONTRIBUTING.md#test-your-code). This wiki shows how to use option #2, using your version of smart-mastering-core in an application, specifically one of the examples that come with this project. (Note that before submitting a PR, you should make sure the unit tests pass.) 

### The dhf-flow Example

The `examples/dhf-flow` example project shows how Smart Mastering works, pulling down the Smart Mastering library from the Internet. You can change it to use your own copy. 

#### Set the Local Version

The first step is to build a local copy of Smart Mastering. To do so, override the `version` property in your `gradle-local.properties` file (if you don't have one, create it in the root directory of the project). It will look like this:

    version=1.0.0-DEV

In this case, I've appended "-DEV" to the current version number. 

#### Build

The next step is to build a local version. From the project's root directory, run this command:

    gradle build

#### Publish

For your new version to be visible, it needs to be published. Maven allows you to publish locally, ie, to your own home directory. 

    gradle publishToMavenLocal

When this finishes, your local Maven repository should have a copy of Smart Mastering Core with the version number you specified in the previous step. Using PowerShell on Windows, I verify the build with this command:

    ls ~/.m2/repository/com/marklogic/community/smart-mastering-core

That listing should include version 1.0.0-DEV (or whatever version you specified above). 

#### Update dhf-flow

Now that you have a local version available, tell the example project to use it. In `examples/dhf-flow/`, create a `gradle-local.properties` file if you don't already have one, then add the following property:

    smartMasteringVersion=1.0.0-DEV

The example project already has `mavenLocal()` listed, so it should be able to find your local version. If you haven't already set up the project, follow the instructions in the README. If you already have, `gradle mlReloadModules` should get the new code loaded. 