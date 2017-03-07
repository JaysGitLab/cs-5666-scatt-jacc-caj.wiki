Using gradle

When you clone our git repo, if you are in a branch that is a gradle project (try the `json` branch as of 3/7/17 1:00pm), you will have a file called `gradlew` and another called `gradlew.bat`.  I'm pretty sure that if you execute either of those, all the gradle stuff you need will be downloaded, if gradle is not already installed on your system.  It looks like if you don't have gradle installed, then instead of using the `gradle` command described below, you need to call `gradlew`.  So, instead of `gradle test` call `./gradlew test`, if you are in the directory that contains `.gradlew`.  Otherwise call `<project-root>/gradlew test`.  Or just add `gradlew` to your path.

Run `gradle test` to test.  It won’t mention the tests unless one fails.  If one fails, it will tell you which one, and also tell you how to get more information.

`gradle build` builds the project into a jar file.  The jar will be at `<project-root>/build/libs/scatt.jar`
You can run the jar by going there and calling java `-cp scatt.jar Scatt`

`gradle check` runs checkstyle.  The checkstyle.xml should be in `<project-root>/config/`  When checkstyle fails, a report is generated and stored in `<project-root>/build/reports/checkstyle/`

All the magic happens in the build.gradle file in the project root.  I added one line there to enable checkstyle in gradle, and another to allow us to use org.json.* for parsing.  It really feels like magic.