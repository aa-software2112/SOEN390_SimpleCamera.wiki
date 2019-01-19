## Ktlint Linter

* Ktlint will run prior to any builds, rebuilds, or syncs. There are two tasks: **Ktlint** and **KtlintFormat**. Both can be found in the Graddle projects tab under _Verification_ and _Formatting_ tabs respectively
* Ktlint will follow the following formatting rules: https://ktlint.github.io/
* It will automatically correct some rules, but will require intervention on somecritical ones (e.g. wildcard imports)
* You can run the linter manually through the terminal using `.gradlew ktlint` or `.gradlew ktlintformat`
* **Important to note**: since the linter recognizes wildcard imports as errors in the coding style, it's best to disable the linter on lines where there are wildcard imports (at the beginning of files).
* Example of a wildcard import: `import android.view.*` (notice the asterisk)
* Example of how to disable the linter on that line: `import android.view.* // ktlint-disable no-wildcard-import`
* **In the case that a build doesn't pass due to a rule being broken, you can either verify the error on your _Gradle Console_ or go to the generated _linting-report_**
* **Linting-report: root directory --> app --> build --> linting_reports**