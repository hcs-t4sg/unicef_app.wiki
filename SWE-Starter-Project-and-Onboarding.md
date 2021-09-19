# Part 1: Introduction
We will be using Flutter, a software development kit by Google, to revamp the UNICEF Pocketbook App. Flutter is written in a programming language called Dart. Don't worry if you've never heard of it! If you have experience with C or Java, the syntax will look very familiar to you. The goal of this starter project is to get you acclimated to the syntax and uses of Flutter and Dart.

First, read through this [simplified introduction to Dart and Flutter.](https://www.freecodecamp.org/news/https-medium-com-rahman-sameeha-whats-flutter-an-intro-to-dart-6fc42ba7c4a3/) It will give you a good idea of what to expect when getting started with Flutter.

Next, make sure you've gone through all the steps on the **setup/installation page** on this wiki.

# Part 2: Example App
Next, try out this **Flutter starter project**! This particular starter project is provided by Codelab.
[Part 1](https://flutter.dev/docs/get-started/codelab)
[Part 2](https://codelabs.developers.google.com/codelabs/first-flutter-app-pt2)

Walk through the example app/starter project very carefully to make sure you understand what it is that they are doing. This will be very helpful in the next portion of our starter project! Please let your SSWEs know if you run into any issues in this portion.

# Part 3: Our App
Now, using what you learned in the example app, set up the basic framework for the UNICEF Pocketbook app in the repo! 

The bottom navbar has already been implemented. Your job is to get the body of the app to **display the 4 different views** of the app (Home, Compare, Reporting, More) based on which tab in the navbar is clicked. The structure/content/functionality of each view should be **contained in a separate file** in the `/sections` folder. No need to implement extensive features in each view right now; the goal is to get the app to display content from the files in `/sections` so that we don't do all of our programming in `main.dart`.

Feel free to modify the structure/implementation of the bottom navbar (if needed) in the implementation process!

**Warning: ** Be careful not to push your starter project to the main branch of this repository. Ask us (Kayla and Matthew) any technical questions if you are unfamiliar with Git—better safe than sorry!

# Part 4: Backend (SQFlite)
Finally, for backend, we'll be using the SQFlite plugin for Flutter.

Spend some time exploring the documentation ([1](https://pub.dev/packages/sqflite)) ([2](https://github.com/tekartik/sqflite)) for this plugin!

We know documentation can be quite dense sometimes, so also read over [this article](https://flutter.dev/docs/cookbook/persistence/sqlite) outlining how SQFlite is used to implement SQLite in Flutter.