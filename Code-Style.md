All files containing sourcecode are formatted according to the Google Java Style Guide (https://google.github.io/styleguide/javaguide.html). Code formatting is enforced on every commit.

 **First time configuration of the IDE is necessary (see init.adoc)**

HINT: Use CTRL+ALT+L (or Code -> reformat code) to manually trigger a code format of the currently opened file.

To get visual feedback regarding styleguide violations on-the-fly check "Treat Checkstyle errors as warnings." and configure the checkstyle intellij plugin like so: 

`File -> Settings -> Other Settings -> Checkstyle -> + -> Use local checkstyle-file and set a name` -> Select `./config/checkstyle/checkstyle-google.xml`