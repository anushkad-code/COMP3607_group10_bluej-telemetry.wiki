# Code Documentation

Base package: comp3607.group10.telemetry. Each package below is annotated with the student who wrote it and every class name links to its generated JavaDoc page.

## API documentation (JavaDoc)

**Browse the full API:** [anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/index.html)

Every class, interface, enum, constructor, method and field has a JavaDoc comment, including private members:

- **Class comments** say what the class is for, which design pattern role it plays and carry an @author tag with the student who wrote it.
- **Method and constructor comments** describe what the method does, with an @param for each parameter, @return for the result and @throws for each checked exception.
- **Field comments** say what the field holds.

The pages are generated from the source with mvn javadoc:javadoc (see [Setup and Running](Setup-and-Running)). The build runs with doclint set to all, and currently gives no warnings.

**Example: a documented method** (from [AbstractReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html))

```java
/**
The template method. It calculates the statistics builds the document with createDocument, addSummary, addDetails and addFooter, saves it to a temporary file and moves it into place so a half-written report is never left behind.

@param session the session being reported on
@param endMillis the end time of the session in epoch milliseconds
@param target where the report should be written
@return the file that was written
@throws IOException if the file cannot be read or written
*/
@Override
public final Path generate(TelemetrySession session, long endMillis, Path target) throws IOException {
```

- bluej (Anushka Dwarika): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/package-summary.html).
- command (Anushka Dwarika): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/package-summary.html).
- model (Anushka Dwarika): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/package-summary.html).
- core (Haeley Parbhoo): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/package-summary.html).
- analytics (Haeley Parbhoo): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/package-summary.html).
- report (Reinaldo Singh): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/package-summary.html).
- **root (`TelemetryService`, `LogErrorHandler`)** (Reinaldo Singh): [package summary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/package-summary.html).

---

## bluej: BlueJ entry point and listeners

**Author: Anushka Dwarika**

These classes are the only part of the code that talks to BlueJ and they turn BlueJ events into commands and return straight away.

- [TelemetryExtension](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/TelemetryExtension.html): Extends BlueJ's Extension. startup() creates the TelemetryService, registers the listeners and the Tools menu. `terminate()` removes the listeners and shuts the service down, waiting up to 10 seconds for the final reports.
- [TelemetryMenuGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/TelemetryMenuGenerator.html): Adds **Tools > Export Telemetry Report**.
- [ExportMenuAction](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ExportMenuAction.html): Runs when the menu item is clicked and asks the service to export now.
- [ExportedFilesMessage](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ExportedFilesMessage.html): Shows a dialog listing the files that were written.
- [MessageDialog](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/MessageDialog.html): Builds the JavaFX information dialog.
- [LogReportsWritten](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/LogReportsWritten.html): Logs the file paths when the final reports are written at shutdown.
- [ListenerContext](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ListenerContext.html): Holds the shared objects every listener needs: the command queue, recorder, event factory and clock.
- [CompileTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/CompileTelemetryListener.html): Records compile started, each compile error and compile succeeded or failed.
- [ClassTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ClassTelemetryListener.html): Records class changes, renames and deletions.
- [PackageTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/PackageTelemetryListener.html): Records project opened and closed, reads the project folder and takes a baseline of the classes already in the project.
- [InvocationTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/InvocationTelemetryListener.html): Records each program run and whether it ended normally, with an exception or was terminated.
- [EditorAttacher](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/EditorAttacher.html): Attaches one EditDocumentListener to each class editor (never twice).
- [EditDocumentListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/EditDocumentListener.html): Records how many characters were inserted and deleted, never the text itself.
- [ClassSnapshotReader](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ClassSnapshotReader.html): Reads a class's name, compile state and method names from BlueJ.

## command: Command pattern

**Author: Anushka Dwarika**

- [Command](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/Command.html): Interface with one method, execute().
- [CommandQueue](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/CommandQueue.html): Interface with submit(Command), used by the listeners.
- [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html): Thread-safe queue plus one worker thread that runs the commands in order. Errors are passed to an ErrorHandler so one bad command never stops the worker.
- [RecordEventCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html): Records one ready-made event.
- [EditCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/EditCommand.html): Records an edit (characters inserted and deleted).
- [ClassStateCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassStateCommand.html): Records a class's new state so new methods can be detected.
- [ClassRenamedCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassRenamedCommand.html), [ClassDeletedCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassDeletedCommand.html): Record a rename or a deletion.
- [BaselineClassesCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/BaselineClassesCommand.html): Records the classes that already existed when a project was opened.
- [ProjectOpenedCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ProjectOpenedCommand.html): Records a project being opened and remembers its folder, so the reports can be saved there.
- [ExportReportsCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ExportReportsCommand.html): Writes the JSON and PDF in the middle of a session.
- [EndSessionCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/EndSessionCommand.html): Ends the session, writes the final reports and deletes the backup.
- [StopCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/StopCommand.html): Tells the worker thread to finish.
- [ReportsWrittenListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ReportsWrittenListener.html): Callback interface for when reports are written.

## model: Data model

**Author: Anushka Dwarika**

- [TelemetryEvent](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/TelemetryEvent.html): One event: type, millisecond timestamp, class name and a map of details.
- [EventType](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/EventType.html): Enum of every event type, for example COMPILE_ERROR and METHOD_DEFINED.
- [DetailKeys](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/DetailKeys.html): Constant names for the detail map, for example charsInserted.
- [ClassSnapshot](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/ClassSnapshot.html): A class's name, compile state, error flag and method names at one moment.
- [RunOutcome](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/RunOutcome.html): Enum for how a run ended: normal, exception, terminated or unknown.
- [EventTimeComparator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/EventTimeComparator.html): Sorts events by timestamp.

---

## core: Observer pattern and event recording

**Author: Haeley Parbhoo**

- [TelemetrySubject](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySubject.html): Subject interface: register, unregister, notifyObservers.
- [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html): Concrete subject. Keeps the list of observers and notifies each one of a new event.
- [TelemetryObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryObserver.html): Observer interface with update(TelemetryEvent).
- [TelemetrySession](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySession.html): Observer that stores the session's event log, student ID, start time and the folder of the last project opened.
- [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html): Receives the work from the commands and publishes events to the hub. When a project opens, it also stores the project folder in the session.
- [TelemetryEventFactory](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryEventFactory.html): Creates every kind of event with the correct type, timestamp and details.
- [ErrorCodeClassifier](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ErrorCodeClassifier.html): Maps a compiler message to an error code, for example "cannot find symbol" to CANNOT_FIND_SYMBOL and "';' expected" to MISSING_SEMICOLON. Unknown messages become OTHER.
- [ClassTracker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ClassTracker.html) / [TrackedClass](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TrackedClass.html): Remember each class's methods, so a METHOD_DEFINED event is created only when a new method appears.
- [EditCoalescer](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/EditCoalescer.html) / [EditBurst](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/EditBurst.html): Group edits less than 2 seconds apart into one edit burst, so the log is not flooded.
- [AnonymousIdProvider](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/AnonymousIdProvider.html): Turns BlueJ's data-collection ID into an anonymous student ID.
- [Clock](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/Clock.html) / [SystemClock](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/SystemClock.html): Interface for the current time, so tests can control time.
- [ErrorHandler](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ErrorHandler.html): Interface for reporting background errors.

## analytics: Statistics

**Author: Haeley Parbhoo**

- [StatisticsCalculator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/StatisticsCalculator.html): Works out all the numbers from the event log: active and idle time (gaps over 60 seconds are idle), compile counts and success rate, runs and runtime exceptions, error frequencies, typing cadence (characters per minute), average compile interval and the class and method timeline.
- [SessionStatistics](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/SessionStatistics.html): Holds all the calculated results for the report generators.
- [ActivityStats](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/ActivityStats.html): Active time, idle time and edit counts.
- [CompileStats](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/CompileStats.html): Total, successful and failed compilations.
- [RunStats](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/RunStats.html): Total runs and runtime exceptions.
- [ErrorFrequency](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/ErrorFrequency.html) / [ErrorFrequencyComparator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/ErrorFrequencyComparator.html): One error code with its count, sorted from most to least frequent.
- [TimelineEntry](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/TimelineEntry.html): One class-created or method-defined entry for the timeline.

---

## report: Template Method pattern and report writing

**Author: Reinaldo Singh**

- [ReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportGenerator.html): Interface: generate(session, endMillis, target) and fileExtension().
- [AbstractReportGenerator<D>](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html): Template Method. Its final generate() calculates the statistics, then calls createDocument, addSummary, addDetails, addFooter and save, writing to a temporary file and moving it into place so a half-written report is never left behind.
- [JsonReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonReportGenerator.html): Builds the JSON document with Gson.
- [JsonMetadata](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonMetadata.html) / [JsonEvent](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonEvent.html): The shapes Gson turns into the JSON metadata block and each event.
- [PdfReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfReportGenerator.html): Builds the one-page PDF: header, then the three sections, each with a table and a chart.
- [PdfCanvas](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfCanvas.html): Helper over PDFBox that draws headings, tables, bar charts, the pie chart and the footer and keeps everything on one page.
- [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html): Runs every generator, saves the files in the BlueJ project folder and names them <project>-telemetry-<date>-<time>.
- [BackupObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html): Observer that saves a JSON backup every two minutes.
- [BackupStore](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupStore.html): Writes, deletes and recovers telemetry-backup.json.
- [Timestamps](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/Timestamps.html): Formats times for JSON (ISO 8601), file names and the PDF.

## Root package

**Author: Reinaldo Singh**

- [TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html): Creates and connects every object (hub, session, recorder, invoker, generators, exporter, backup). Starts the worker, recovers any leftover backup and handles export and shutdown.
- [LogErrorHandler](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/LogErrorHandler.html): Writes background errors to BlueJ's log instead of crashing.
