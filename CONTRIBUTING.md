Contributing to the Flutter Google Api Availability plugin
=============================================

What you will need
------------------

 * A Linux, Mac OS X, or Windows machine (note: to run and compile iOS specific parts you'll need access to a Mac OS X machine);
 * git (used for source version control, installation instruction can be found [here](https://git-scm.com/));
 * The Flutter SDK (installation instructions can be found [here](https://flutter.io/get-started/install/));
 * A personal GitHub account (if you don't have one, you can sign-up for free [here](https://github.com/))

Setting up your development environment
---------------------------------------

 * Fork `https://github.com/Baseflow/flutter-google-api-availability` into your own GitHub account. If you already have a fork and moving to a new computer, make sure you update you fork.
 * If you haven't configured your machine with an SSH key that's known to github, then
   follow [GitHub's directions](https://help.github.com/articles/generating-ssh-keys/)
   to generate an SSH key.
 * Clone your forked repo on your local development machine: `git clone git@github.com:<your_name_here>/flutter-google-api-availability.git`
 * Change into the `flutter-google-api-availability` directory: `cd flutter-google-api-availability`
 * Add an upstream to the original repo, so that fetch from the main repository and not your clone: `git remote add upstream git@github.com:Baseflow/flutter-google-api-availability.git`

Running the example project
---------------------------

 * Change into the example directory: `cd google_api_availability/example`
 * Run the App: `flutter run`

Contribute
----------

We really appreciate contributions via GitHub pull requests. To contribute take the following steps:

 * Make sure you are up to date with the latest code on `main`:
   * `git fetch upstream`
   * `git checkout upstream/main -b <name_of_your_branch>`
 * Apply your changes
 * Bump the package's `version:` in `pubspec.yaml` following [semver](https://dart.dev/tools/pub/versioning) and add a matching `## x.y.z` entry, without a date, to its `CHANGELOG.md`. Pull requests that only change docs or CI skip this step.
 * Verify your changes and fix potential warnings/ errors:
   * Check formatting: `dart format .`
   * Run static analyses: `flutter analyze`
   * Run unit-tests: `flutter test`
 * Commit your changes: `git commit -am "<your informative commit message>"`
 * Push changes to your fork: `git push origin <name_of_your_branch>`

Send us your pull request:

 * Go to `https://github.com/Baseflow/flutter-google-api-availability` and click the "Compare & pull request" button.

 Please make sure you solved all warnings and errors reported by the static code analyses and that you fill in the full pull request template. Failing to do so will result in us asking you to fix it.

Changes that span more than one package
---------------------------------------

Open one pull request per package. Each package has its own version and is released on its own, so maintainers need to merge and publish them one at a time. Skip any package your change does not touch.

 1. `google_api_availability_platform_interface`. The other packages depend on it, so it is merged and published first.
 2. `google_api_availability_android`, the Android implementation. If it uses something new from the platform interface, raise its `google_api_availability_platform_interface` constraint to the version that added it.
 3. `google_api_availability`, the app-facing package. Raise its constraints to the new versions from steps 1 and 2. Check major versions in particular: `^1.1.0` does not allow `2.0.0`.

You can open the later pull requests as drafts while you wait. One that uses an unpublished API fails CI until the package it needs is on pub.dev. Describe the whole change in the first pull request and link the others to it.
