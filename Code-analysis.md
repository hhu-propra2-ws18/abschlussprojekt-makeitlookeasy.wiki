## sonarcloud
The app is available online on sonarcloud  at https://sonarcloud.io/organizations/ausleiherino24/.

Running the gradle-task _sonarqube_ will trigger a new analysis run, but the analysis is also automatically triggered on every new commit by travisCI.

The plugin _SonarLint_ marks sonarqubes findings locally in the IDE.

## PMD
To perform a local PMD run with the intellij PMD plugin do the following: 

`Settings -> Other Settings -> PMD -> + and then select ./config/pmd/ruleset.xml.`  
  
To run the analysis: `Tools -> Run PMD -> custom rules -> ruleset`.  

## General
Spotbugs, Pitest ("tests the tests"), jacoco (coverage) and the build time is being run/calculated automatically along with the task _check_. Its output is visible via stdout on the console.
