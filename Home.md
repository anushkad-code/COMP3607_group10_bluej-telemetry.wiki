# BlueJ Telemetry Extension (COMP 3607 Group 10)

## Purpose

Lecturers can see a student's final code, but not how the student got there. This project is a BlueJ extension that quietly records what a student does while programming: compiling, the errors they get and fix, running their code and creating classes and methods. When the BlueJ session ends it writes a JSON log and a one-page PDF report. A lecturer can read the report to see how much of the session was active, which errors held the student back as well as how the code grew and then decide what help the student needs.

**Scope area:** student coding telemetry for the BlueJ IDE.

**Demo video:** [Watch on YouTube](https://youtu.be/REPLACE-WITH-VIDEO-ID)

**API documentation (JavaDoc):** [https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/index.html)

**Source code:** [github.com/anushkad-code/COMP3607_group10_bluej-telemetry](https://github.com/anushkad-code/COMP3607_group10_bluej-telemetry)

## Team

**Anushka Dwarika**, BlueJ integration and Command pattern lead. Wrote the bluej, command and model packages: the extension entry point, the four BlueJ listeners, the Tools menu, every command and the background worker (TelemetryInvoker) and the event model. Set up the Maven build, the JavaDoc site and the repository. Wrote 24 tests.

**Haeley Parbhoo**, event recording, analytics and Observer pattern lead. Wrote the core and analytics packages: the Observer subject and observers, the recorder, error-code classification, class and method tracking, edit grouping and every statistic in the reports. Wrote 59 tests.

**Reinaldo Singh**, reports, integration and Template Method pattern lead. Wrote the report package, TelemetryService and LogErrorHandler: the JSON and PDF generators, file naming and saving and the two-minute backup with crash recovery. Wrote the shared test helpers, the README and the test data. Wrote 27 tests.


Each member also wrote the wiki sections on their own code. See [Team Contributions](Team-Contributions) for the full breakdown.

## Scope objectives

1. **Record IDE activity without slowing BlueJ down.** Capture project, class, compile, run and edit events through the BlueJ Extensions API and do all slow work on a background thread.
2. **Group compilation errors by type.** Store every compile error with its message, an error code, the file the line and a timestamp.
3. **Measure how the session was spent.** Work out active time versus idle time (a gap of more than 60 seconds is idle), compile success, runs and runtime exceptions typing cadence and how often the student compiled.
4. **Show how the code grew.** Build a timeline of when each class and method first appeared.
5. **Produce two reports per session.** A machine-readable JSON log and a one-page PDF with a table and a chart for each section.
6. **Protect the student.** Never store what the student types and use an anonymous student ID.
7. **Never lose a session.** Back up every two minutes and recover the backup if BlueJ closes unexpectedly.

The full list of what is and is not tracked is on [Project Scope](Project-Scope).

## Wiki contents

- [Project Scope](Project-Scope): What is tracked, what is ignored and the outputs
- [Setup and Running](Setup-and-Running): Building the jar installing it in BlueJ using it and where the reports go
- [Design and Patterns](Design-and-Patterns): Class diagrams where each pattern is used, annotated code, benefits and the SOLID principles
- [Code Documentation](Code-Documentation): Every package and class with its author and a link to its JavaDoc page
- [Report Formats](Report-Formats): The JSON keys and the PDF layout
- [Testing and Evaluation](Testing-and-Evaluation): The 110 JUnit 5 tests, 97% coverage and how we evaluated the extension
- [Use Cases](Use-Cases): High, medium and low activity sessions each with a recommendation
- [Team Contributions](Team-Contributions): Who wrote which code, tests and wiki pages

## Technology

- **Java 21 and the BlueJ Extensions API (bluej.extensions2)**: Listening to BlueJ events
- **Maven**: Building, testing, packaging and generating the JavaDoc
- **Gson**: Writing the JSON report
- **Apache PDFBox**: Drawing the PDF report
- **JUnit 5, Mockito and JaCoCo**: Unit tests, test doubles for BlueJ objects and code coverage (75% minimum, 97% reached)
