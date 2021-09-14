# Installation and Setup
Follow these instructions to get all the necessary software installed! Ask the SSWEs for help if you have any questions. 
## Flutter/Android Studio installation
Navigate to the Flutter installation instructions found for your operating system [here](https://flutter.dev/docs/get-started/install). Then follow the steps in the following sections:
 - **Get the Flutter SDK**
 - **Update your path**
	 - Note: Mainly for Windows users. If you did the above section in MacOS correctly then this is likely not necessary.
 - **Run flutter doctor**
	 - Note: It's okay to not have all of the boxes checked in `flutter doctor`.
 - **Install Android Studio**
 - **Set up the Android emulator**
	 - Ignore step 1: Enable VM acceleration.
	 - Select a device of your choice (ideally something newer). Coordinate with your fellow SWEs so that you choose different devices; code/visuals should work across multiple screen sizes!
	 - Select Android R for the system image.
	 - Make sure to run the emulator at least once.
 - **Agree to Android Licenses**
	 - Note: Run `flutter doctor` first. If you get a "missing command line tools" error, see [this](https://stackoverflow.com/questions/51518175/flutter-android-sdk-is-missing-command-line-tools) for help.

## Set up VSCode

Make sure you have [VSCode](https://code.visualstudio.com) installed.

Install the Flutter and Dart plugins for VSCode using the instructions [here](https://flutter.dev/docs/get-started/editor?tab=vscode).

## Clone Github repo

If you haven't already, install [Git](https://www.atlassian.com/git/tutorials/install-git) on your system.

Clone the GitHub repo into a desired location. [Here](https://docs.github.com/en/enterprise-server@2.22/repositories/creating-and-managing-repositories/cloning-a-repository) are instructions if you need!

## Test run

Open the repo folder (`/unicef-app`) in VSCode and complete the following sections from [here](https://flutter.dev/docs/get-started/test-drive?tab=vscode):
 - **Run the app**
	 - Note: In the bottom bar, select the device emulator you made earlier in Android Studio.
 - **Try hot reload**
