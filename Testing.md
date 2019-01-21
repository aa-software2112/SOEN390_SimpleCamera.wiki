# Unit Testing with JUnit
## **Writing tests**
* All unit test files must be created in the following directory: root -> app -> src -> test
* Here are two links to help you get started with JUnit: 
  * https://www.baeldung.com/junit-5-kotlin
  * https://blog.philipphauer.de/best-practices-unit-testing-kotlin/

## **Running tests**
There are two ways to run unit tests:

### 1. Run the test suite of the class
This will run all unit tests belonging to a single class
![](https://user-images.githubusercontent.com/25628075/51432090-f73b9b80-1bff-11e9-80a8-d09d402592f1.png)
![](https://user-images.githubusercontent.com/25628075/51432056-7f6d7100-1bff-11e9-8ea7-b3033a15d7c6.png)

### 2. Run from the terminal using graddle commands
You can run the all unit tests in the project using `./gradlew runUnitTests` through the terminal

# (OLD)
This repository uses Travis CI for testing purposes. A tentative desired set of steps (still not yet implemented) for the testing environment is as follows:

[Intro to unit testing with Kotlin](https://github.com/dbacinski/Android-Testing-With-Kotlin/blob/master/docs/Unit-Testing-Introduction.md)

[Mocking dependencies using Mockito](https://github.com/dbacinski/Android-Testing-With-Kotlin/blob/master/docs/Unit-Testing-Mockito.md)

[Various testing frameworks](https://spin.atomicobject.com/2018/10/07/kotlin-unit-testing/)

Application Level Testing - Note that these steps are for testing the functionality (which runs on the android runtime) of the application - they are not java-based unit tests (of methods or classes)
1. Clean the previous application build
2. Build the current version of the application - debug and (optionally) release
3. Start an emulator specified by the model _<pick an emulator>_ specified by emulator -avd avd_name ([See this link for more information for deploying app on emulator)](https://developer.android.com/studio/build/building-cmdline)) [See this link for testing on an emulator through the command line](https://developer.android.com/studio/test/command-line)
4. Install the debug application using "adb" 
5. Create a test script (in any language) that will send to the command line, adb commands that will allow sending specific events to the emulator in order to test specific functionality.

Unit level testing - Note this runs unit tests whose purpose is to test at the class and function level - not the application functionality
1. Clean the previous application build
2. Build the current version of the application - debug and (optionally) release
3. Create unit tests in Android Studio ([See section 2.3 for details on how to do this](http://www.vogella.com/tutorials/AndroidTesting/article.html#androidtesting_unittests))
4. Run "gradlew test" to run the unit tests created in step 3

