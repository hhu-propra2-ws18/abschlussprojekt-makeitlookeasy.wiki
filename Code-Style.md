All files containing sourcecode are formatted according to the Google Java Style Guide (https://google.github.io/styleguide/javaguide.html). Code formatting is enforced on every commit.

HINT: Use `CTRL+ALT+L` or `Code -> reformat code`) to manually trigger a code format of the currently opened file.

### Visual feedback
To get visual feedback regarding styleguide violations on-the-fly check "Treat Checkstyle errors as warnings." and configure the checkstyle intellij plugin like so: 

`File | Settings | Other Settings | Checkstyle -> + -> Use local checkstyle-file and set a name -> Select ./config/checkstyle/checkstyle-google.xml`

### Importing the code-style settings in the intelliJ formatter:
`File | Settings | Editor | Code Style | Java  -> "three little dots" -> -> Import Scheme -> IntelliJ Idea code style XML -> Then use ./config/checkstyle/intellij-java-google-style.xml`

### Force code formatting on every commit:
`File | Settings | Version Control | Commit Dialog -> Then check the following:`

  * Reformat code
  * Rearrange code
  * Optimize imports
  * Cleanup

(Rest can/should be unchecked)

NOTE: The file-scope, which was set in the code-analysis part, can and should also be applied to the code reformatting, to not trigger unnecessary files.