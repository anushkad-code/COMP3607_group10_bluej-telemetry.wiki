# Setup and Running

*Written by: Anushka Dwarika*

## Requirements

- BlueJ 5 with Extensions API 3.3 or later (the extension checks this in [TelemetryExtension.isCompatible()](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/TelemetryExtension.html#isCompatible%28%29))
- Java 21 (JDK)
- Maven 3.9 or later
- Git

## 1. Get the code

```
git clone https://github.com/anushkad-code/COMP3607_group10_bluej-telemetry.git
cd COMP3607_group10_bluej-telemetry
```

## 2. Add BlueJ's library

bluej.jar is not stored in the repository, because it belongs to BlueJ. Copy it from your BlueJ installation into a lib folder:

```
mkdir lib
copy "C:\Program Files\BlueJ\lib\bluej.jar" lib\
```

## 3. Build and test

```
mvn clean verify
```

This compiles the code, runs all 110 tests, checks that coverage is at least 75%, and builds target\bluej-telemetry-1.0.0.jar. 
Gson and PDFBox are packed inside that jar, so it is the only file BlueJ needs. The build should end with BUILD SUCCESS.

## 4. Install in BlueJ

1. Close BlueJ.
2. Copy target\bluej-telemetry-1.0.0.jar into C:\Program Files\BlueJ\lib\extensions2\.
3. Start BlueJ. **Help > Installed Extensions** should list **BlueJ Telemetry 1.0.0**.

To uninstall, close BlueJ and delete the jar from extensions2.

## 5. Use it

Nothing needs to be switched on. Every BlueJ launch is recorded as one session. Work as normal: open a project, create and edit classes, compile and run code.

- **Export during a session:** choose **Tools > Export Telemetry Report**. A message lists the JSON and PDF files that were written and recording carries on.
- **When BlueJ closes:** the extension writes the final JSON and PDF for the whole session.

## 6. Where the reports go

The reports are saved **inside the BlueJ project folder** (the folder that holds the project's .java files). If more than one project was opened in a session the last one opened is used. Each file is named after the project and the time the session ended, so every session gets its own files.

- <project>-telemetry-<date>-<time>.json goes in the blueJ project folder. On export and when BlueJ closes.
- <project>-telemetry-<date>-<time>.pdf goes in the blueJ project folder. On export and when BlueJ closes.
- telemetry-backup.json goes in Documents\BlueJ Telemetry Reports. Saved every two minutes while BlueJ is open.
- telemetry-recovered-<date>-<time>.json goes in Documents\BlueJ Telemetry Reports. Created at start-up if the last session did not close properly.

If no project was opened, the JSON and PDF are saved in Documents\BlueJ Telemetry Reports instead. The naming is done by [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html).

## 7. Privacy

The student ID in the reports is an anonymous ID made from BlueJ's data-collection ID by [AnonymousIdProvider](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/AnonymousIdProvider.html), so no real name or student number is stored. The extension never stores what the student types, only that an edit happened and how many characters were inserted or deleted.

## 8. Generate the API documentation

Every class, method and field has a JavaDoc comment. To rebuild the HTML pages:

```
mvn javadoc:javadoc
```

The pages are written to docs\apidocs and published with GitHub Pages at [anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/index.html).
The build is set to include private members and to check every comment (doclint set to all), so a missing or broken comment shows up as a warning.

## Run the use cases yourself

The repository's test-data\projects folder has the three BlueJ projects used in [Use Cases](Use-Cases). Copy a folder out of the repository, open it in BlueJ with **Project > Open Non BlueJ...**, follow the steps on the Use Cases page and close BlueJ. The reports appear in that project folder. Close and reopen BlueJ between use cases, because each launch is one session.
