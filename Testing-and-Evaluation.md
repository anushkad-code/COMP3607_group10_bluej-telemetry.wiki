# Testing and Evaluation

*Written by: Anushka Dwarika, Haeley Parbhoo, Reinaldo Singh*

## Running the tests

```
mvn clean verify
```

This runs all **110 JUnit 5 tests** and then the JaCoCo coverage check. The build fails if coverage drops below 75%. The latest run passed all 110 tests with **97% instruction coverage**.

To run one test class, for example:

```
mvn test -Dtest=StatisticsCalculatorTest
```

The coverage report is written to target\site\jacoco\index.html.

**Demo video:** the test suite running, with its results and three example tests is shown in our [demo video](https://youtu.be/REPLACE-WITH-VIDEO-ID).

TelemetryExtension and TelemetryMenuGenerator are left out of the coverage count because they only run inside a live BlueJ window. They are checked by hand in the [Use Cases](Use-Cases).

## Latest results

- **Tests run**: 110
- **Failures and errors**: 0
- **Instruction coverage (JaCoCo)**: 97% (75% required)
- **JavaDoc warnings (doclint all)**: 0

## Test data

The repository's test-data folder has the three use-case BlueJ projects and the expected JSON and PDF output for each. See [Use Cases](Use-Cases).

## How the tests avoid needing BlueJ or real time

- **ManualClock** replaces the system clock, so a test can move time forward, for example to check that a backup is written only once every two minutes.
- **CollectingQueue** collects commands instead of running them on a thread so listener tests can run them one by one.
- **RecordingObserver**, **CollectedErrors** and **CollectedFiles** record what was notified, reported or written so the tests can check it.
- **TestData** and **SampleSessions** build ready-made events and sessions.
- JUnit's @TempDir gives each report test its own empty folder.

## What is tested

The brief asks for three areas. The table shows which tests cover each one.

- **Telemetry parser and event listeners**: CompileTelemetryListenerTest, ClassTelemetryListenerTest, InvocationAndPackageListenerTest, TelemetryEventFactoryTest, ErrorCodeClassifierTest, ClassTrackerTest, EditCoalescerTest
- **JSON serialiser**: JsonReportGeneratorTest, BackupTest
- **Report data aggregators**: StatisticsCalculatorTest, PdfReportGeneratorTest

## Three example tests

These are the three tests shown in the demo video, one from each member.

### Example 1: a failed compile is recorded with its error (Anushka Dwarika)

From CompileTelemetryListenerTest. It tests [CompileTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/CompileTelemetryListener.html) and the commands it creates.

```java
@Test
public void aFailedUserCompileIsRecordedWithItsError() throws Exception {
    listener.compileStarted(event(CompileEvent.EventType.COMPILE_START_EVENT, true));
    CompileEvent error = event(CompileEvent.EventType.COMPILE_ERROR_EVENT, true);
    error.setErrorLineNumber(12);
    error.setErrorMessage("cannot find symbol - variable radius");
    listener.compileError(error);
    listener.compileFailed(event(CompileEvent.EventType.COMPILE_FAILED_EVENT, true));

    List<TelemetryEvent> events = support.runQueued();
    assertEquals(Arrays.asList(EventType.COMPILE_STARTED, EventType.COMPILE_ERROR, EventType.COMPILE_FAILED),
            TestData.typesOf(events));
    TelemetryEvent recorded = events.get(1);
    assertEquals("Circle", recorded.getClassName());
    assertEquals("12", recorded.getDetail(DetailKeys.LINE));
    assertEquals("CANNOT_FIND_SYMBOL", recorded.getDetail(DetailKeys.ERROR_CODE));
}
```

**What it shows:** the listener is given the same events BlueJ would send. 
The commands it queued are then run and the test checks that the three events were recorded in order and that the error kept its class, its line number and the right error code.

### Example 2: gaps over 60 seconds count as idle (Haeley Parbhoo)

From StatisticsCalculatorTest. It tests [StatisticsCalculator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/StatisticsCalculator.html).

```java
@Test
public void gapsOverTheThresholdAreIdle() {
    assertEquals(300, stats.getActivity().getIdleTimeSec());
    assertEquals(210, stats.getActivity().getActiveTimeSec());
    assertEquals(210.0 / 510.0, stats.getActivity().getActiveShare(), DELTA);
}
```

**What it shows:** the sample session is 510 seconds long and has fixed timestamps with long pauses, so the right answer is known in advance: exactly 300 seconds idle and 210 seconds active.

### Example 3: the JSON has exactly the keys promised in the scope (Reinaldo Singh)

From JsonReportGeneratorTest. It tests [JsonReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonReportGenerator.html).

```java
@Test
public void metadataHasExactlyTheKeysPromisedInTheScope() {
    Set<String> keys = root.getAsJsonObject("metadata").keySet();
    assertEquals(new HashSet<String>(Arrays.asList("studentID", "sessionStart", "sessionEnd",
            "sessionDurationSec", "totalCompilations", "successfulCompilations", "failedCompilations",
            "totalRuns", "runtimeExceptions", "activeTimeSec", "idleTimeSec", "totalEdits",
            "typingCadenceCpm", "averageCompileIntervalSec")), keys);
}
```

**What it shows:** a real report is written to a temporary folder and read back. The metadata must have every key in the scope and no extra ones.

## Test classes by author

### Anushka Dwarika (24 tests)

- ClassTelemetryListenerTest (5 tests) checks, for example, that a new class that compiles with a method is recorded, typing becomes an edit burst with counts only, each editor is attached only once, renames and removals.
- CompileTelemetryListenerTest (4 tests) checks, for example, that a failed compile records its error with line number and error code. Only the file name is kept, never the full path.
- InvocationAndPackageListenerTest (3 tests) checks, for example, that runs record how they ended. Project open and close are recorded with the project folder.
- CommandsTest (3 tests) checks, for example, that recording commands reach the recorder. Export keeps the session open. Ending the session writes the reports and removes the backup.
- TelemetryInvokerTest (4 tests) checks, for example, that commands run in order on the worker thread; a failing command is reported and later ones still run. Submit never blocks. Submit is rejected after shutdown.
- TelemetryEventTest (5 tests) checks, for example, that details are copied and cannot be changed afterwards. An event must have a type.

### Haeley Parbhoo (59 tests)

- StatisticsCalculatorTest (14 tests) checks, for example, that gaps over 60 seconds are idle; active plus idle equals the duration; errors are grouped by code, most frequent first. An empty session causes no division by zero.
- ErrorCodeClassifierTest (11 tests) checks, for example, that compiler messages map to the right codes. Unknown messages become OTHER.
- TelemetryEventFactoryTest (9 tests) checks, for example, that every event type is built with the right details.
- ClassTrackerTest (8 tests) checks, for example, that a method is only reported the first time it appears.
- TelemetryRecorderTest (7 tests) checks, for example, that recorded work reaches the hub. Opening a project remembers its folder.
- EditCoalescerTest (4 tests) checks, for example, that edits close together become one burst.
- TelemetryHubTest` (3 tests) checks, for example, that registered observers are notified; unregistered ones are not.
- AnonymousIdProviderTest (3 tests) checks, for example, that the same seed always gives the same anonymous ID.

### Reinaldo Singh (27 tests)

- JsonReportGeneratorTest (8 tests) checks, for example, that output is valid JSON; metadata has exactly the scope's keys; every event has type, timestamp, className and details. No temporary file is left.
- PdfReportGeneratorTest (5 tests) checks, for example, that a typical report contains every section; it stays within one page even for 500 classes. An empty session still gives a report. Unusual characters do not break the PDF.
- BackupTest (4 tests) checks, for example, that backs up at most once per interval. Failures are reported not thrown. A leftover backup is recovered under a new name. Discard removes it.
- PdfCanvasTest (3 tests) checks, for example, that characters the PDF font cannot show are replaced, Long text is shortened to fit; the page limit is enforced.
- ReportExporterTest (4 tests) checks, for example, that both files are named after the project and time. They are saved in the opened project folder. Without a project they go to the default folder. Unsafe characters in a project name are replaced.
- TelemetryServiceTest (3 tests) checks, for example, that a full session produces the JSON and PDF and cleans up the backup. A backup left by a crash is recovered at start-up.

## Evaluation

We evaluated the extension in two ways: the automated tests above, and by running it inside BlueJ for the three sessions on [Use Cases](Use-Cases), then checking the reports against what we did.

- **Record IDE activity without slowing BlueJ**: met. Checked with TelemetryInvokerTest checks that submit never blocks and work runs on the worker thread. In BlueJ typing and compiling stayed smooth during all three use cases.
- **Group compile errors by type**: met. Checked with ErrorCodeClassifierTest, CompileTelemetryListenerTest. Use Case 3 shows three different error codes.
- **Measure how the session was spent**: met. Checked with StatisticsCalculatorTest. the Use Case 2 PDF shows the idle slice from the one-minute pause.
- **Show how the code grew**: met. Checked with ClassTrackerTest, StatisticsCalculatorTest. The timelines in all three PDFs.
- **Produce a JSON log and a one-page PDF**: met. Checked with JsonReportGeneratorTest, PdfReportGeneratorTest (one page even with 500 classes). Real files for each use case.
- **Protect the student**: met. Checked with EditDocumentListener stores counts only. CompileTelemetryListenerTest checks that only the file name is kept. AnonymousIdProviderTest.
- **Never lose a session**: met. Checked with BackupTest, TelemetryServiceTest (crash recovery).

### Limitations

- Methods are only read from a class that compiles because BlueJ only reports them then. A class that never compiles shows no methods in the timeline.
- BlueJ reports only the first compile error per compile so a file with several mistakes shows them one compile at a time.
- TelemetryExtension and TelemetryMenuGenerator need a live BlueJ window so they are tested by hand rather than by JUnit.
- The idle threshold is fixed at 60 seconds.
