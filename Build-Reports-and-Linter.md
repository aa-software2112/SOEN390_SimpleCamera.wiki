## Ktlint Linter

There are two linting tasks defined in the project: **Ktlint** and **KtlintFormat**

**Ktlint**: this task can be run in the terminal via the Graddle command `./gradlew ktlint`. When you run the task, if it finds a formatting error (such as in the case of the code highlighted in red in Figure 1 below), it **WILL** crash. Therefore, if ktlint crashes it means there **is** a linting error in the code that you **must** absolutely fix. However, prior to crashing, **it will notify you where the error is, what line it is, and what type of error it is.**

**KtlintFormat**: this task can be run in the terminal via the Graddle command `./gradlew ktlintformat`. If this task finds a **non-critical** linting error, it will **automatically** correct it. This is the case in Figure 1 below, where the constructor of the ChangeResolutionDialog class did not conform to the coding style and changed it to the code highlighted in green. However, for more **critical** errors, the linter will **not** be able to fix them automatically and it will instead crash and notify you of what the error is. Such is the case with wildcard imports (detailed example in the bullets below). In these cases, you **must** manually go into the code and **fix** them, or in my case with the wildcard imports, disable the linter on that specific line. However, I strongly discourage disabling the linter for anything other than that. As the linter is there to provide consistency in the coding style. Disabling the linter at too many places will negate its purpose.

![Figure 1](https://user-images.githubusercontent.com/25628075/51495111-31847480-1d89-11e9-95a0-5c715ab0f3e7.png)

* Best practice: run **Ktlint** or **KtlintFormat** prior to any syncs, builds or rebuilds. You can do this by clicking on the gradle tab on the right side of Android Studio, finding the Ktlint and KtlintFormat tasks, right clicking on them and selecting 'run before syncs/builds/rebuilds'
* Ktlint will follow the following formatting rules: https://ktlint.github.io/
* It will automatically correct some rules, but will require intervention on some **critical** ones (e.g. wildcard imports)

**Important to note**: since the linter recognizes wildcard imports as errors in the coding style, it's best to disable the linter on lines where there are wildcard imports (at the beginning of files).
* Example of a wildcard import: `import android.view.*` (notice the asterisk)
* Example of how to disable the linter on that line: `import android.view.* // ktlint-disable no-wildcard-import`
* **In the case that a build doesn't pass due to a rule being broken, you can either verify the error on your _Gradle Console_ or go to the generated _linting-report_**
* **Linting-report: root directory --> app --> build --> linting_reports**