# Acceptance Testing

If your responsibility is to write an acceptance test _procedure_ - usually after having implemented a feature - read _Writing Acceptance test procedures_ below

If your responsibility is to run the acceptance tests and record their pass/fail status, read _Writing Acceptance test procedures_ and _Running and recording Acceptance test results_ below

If you are concerned with programming the acceptance tests (for automated acceptance tests), then skip to the section entitled: _Creating Acceptance Tests in Android Studio_

## Acceptance Test Procedures

### Writing Acceptance test procedures
[Follow this link to the Acceptance Test document](https://docs.google.com/document/d/1HGzpjKrG4jJgbl7bbsN1vCuTvf9UJ68ynRmPkmYnWYw/edit#). This document must be used to track the acceptance tests. All acceptance tests should start from this document, where it will be formally described for use by those responsible for testing. The Acceptance Tests document will also track all the test attempts, their outcomes, and respective defect charts that describe the failure of a given acceptance test for reproduction and bug-fixing purposes. 

### Running and recording Acceptance test results
[Follow this link to the Acceptance Test Spreadsheet](https://docs.google.com/spreadsheets/d/1wYcjEvZYZtZc_x6qsHpTqFP1Pwi1PFaf4_Bbau7WxtQ/edit#gid=0). This spreadsheet will store relevant and tabulated information (that will be inserted into the Acceptance Test document) of each acceptance test performed, with linked defect charts for a failed acceptance test. Once a release's acceptance tests have been completed, the tables created in the Acceptance Test Spreadsheet should be linked (copied) into the Acceptance Test document and served as a release-level Validation document

## Creating Acceptance Tests in Android Studio

### Acceptance Testing using "Record" feature in Android Studio

It is possible to write acceptance tests using Android Studio without much coding at all. This can be done through either an emulator or actual Android device. 
1. Press File > "Record Espresso Test" (See Image 1 below)
2. From here, you will be prompted to select either an emulated device, or an actual Android device (if it is plugged in).
3. If you wish to use an emulator, you must first create one. To do that, [follow Step 2 on this link](https://docs.expo.io/versions/latest/workflow/android-studio-emulator/)
4. After selecting the device over which to record, run the exact steps (interactions with the application) you wish to be run in the acceptance test, and the recorder will register these interactions and convert them to acceptance test code. (See Image 2 below)
5. Once you have performed the set of interactions necessary that are necessary for the acceptance test to "pass", you must add assertion(s). Infact, these assertions can be performed throughout the acceptance test if there are multiple assertions to make during the interactions. In other words, it is not necessary to wait until the end of the acceptance test to run assertions - they can be made throughout the test. The assertions can be added through the "Add Assertion" button (See Image 2 below). 
6. When you are done with all interactions and assertions, press "OK". You will be prompted to pick an output language (choose Kotlin) and file name; the test file will be generated in app > src > androidTest > kotlin > com.simplemobiletools.camera.activities > testFileName.kt. 
7. This test file can now be run on an emulator or Android device by opening the test file and pressing "Run <fileName>".
8. You will be prompted to select and emulator or Android device on which to run the acceptance test. Select one and run the test. 

![image](https://user-images.githubusercontent.com/22150653/52352752-325d0d80-29fb-11e9-9702-2f2b2ad77f5a.png)
<Image 1 ^>
___

![image](https://user-images.githubusercontent.com/22150653/52353658-fc208d80-29fc-11e9-8eb9-a5dae5426daf.png)
<Image 2 ^>
___
![image](https://user-images.githubusercontent.com/22150653/52354311-2aeb3380-29fe-11e9-9595-66a6e93722be.png)
<Image 3 ^>

### Acceptance Testing writing code
1. Instead of using an emulator or Android device to "record" actions, code can be written to perform desired actions.
2. Create a new test file in app > src > androidTest > kotlin > com.simplemobiletools.camera.activities > YourTestName.kt
3. Follow the current example of the MainActivityTest.kt acceptance test to grant the permissions needed to run the application. It would be beneficial to inherit this class for every new test class so that duplicate code does not need to be written for the granting of permissions. Add any generic test-helper functions in MainActivityTest.kt and use it through inheritance if needed. (MainActivityTest.kt will be renamed to something more relevant, and when that time comes, replace the old name with the new in this guide).
4. Once your tests are ready to run, go to step 7. in the section _Acceptance Testing using "Record" feature in Android Studio_