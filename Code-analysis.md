## sonarcloud
The app is available online on sonarcloud  at https://sonarcloud.io/organizations/ausleiherino24/.

Running the gradle-task _sonarqube_ will trigger a new analysis run, but the analysis is also automatically triggered on every new commit by travisCI.

The plugin _SonarLint_ marks sonarqubes findings locally in the IDE.

## PMD
To perform a local PMD run with the intellij PMD plugin do the following: 

`File | Settings | Other Settings | PMD -> + and then select ./config/pmd/ruleset.xml.`  
  
To run the analysis: `Tools -> Run PMD -> custom rules -> ruleset`.  

## Define file-scope to speed-up code analysis
`Analyse -> Inspect code- > Check 'Custom scope' -> Click 'three little dots' next to scope -> + -> local -> Set any name -> paste the below in pattern -> apply -> OK -> Use the default inspectio profile -> OK to start analysis`
```
file[de.propra2.ausleiherino24]:src/main/resources/templates//*||file[de.propra2.ausleiherino24]:src/main/resources/templates/admin//*||file[de.propra2.ausleiherino24]:src/main/resources/templates/fragments//*||file[de.propra2.ausleiherino24]:src/main/resources/templates/shop//*||file[de.propra2.ausleiherino24]:src/main/resources/templates/user//*||file[de.propra2.ausleiherino24]:src/test/java//*||file[de.propra2.ausleiherino24]:src/main/java//*||file:docker-compose-dev.yml||file:ausleiherinoDockerfile||file:docker-compose.yml||file:documentation.md||file:.travis.yml
```

## Spelling
Install the plugin _hunspell_  
Download the 4 files for english and german and place them anywhere on the local machine  
`File | Settings | Editor | Spelling + -> Add both .dic files from slack -> check 'use single dictionary for saving words/application level' -> apply -> OK`  

Open `File | Settings | Editor | Inspections` and make sure that spelling is checked. Typing 'spelling' in the search bar of the settings view should get you there.  

## General
Spotbugs, Pitest ("tests the tests"), jacoco (coverage) and the build time is being run/calculated automatically along with the task _check_. Its output is visible via stdout on the console.


