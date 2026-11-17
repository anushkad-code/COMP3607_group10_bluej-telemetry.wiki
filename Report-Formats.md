# Report Formats

*Written by: Reinaldo Singh*

Both files are saved in the BlueJ project folder and named <project>-telemetry-<date>-<time>, for example UseCase2-telemetry-20261115-110231.json. Sample files for the three use cases are in the repository's test-data/sample-output folder.

## JSON file

The file has a schemaVersion, then two parts: metadata and events.

### Metadata keys

- studentID: Anonymous ID such as student-a1b2c3d4 (no real name)
- sessionStart, sessionEnd: ISO 8601 timestamps in UTC
- sessionDurationSec: Length of the session
- totalCompilations, successfulCompilations, failedCompilations: Compile counts
- totalRuns, runtimeExceptions: Program runs and how many ended with an exception
- activeTimeSec, idleTimeSec: Gaps over 60 seconds count as idle
- totalEdits: Number of edits (each change to the text)
- typingCadenceCpm: Characters typed per minute while editing
- averageCompileIntervalSec: Average time between compiles

### Event fields

- type: For example COMPILE_ERROR, CLASS_CREATED, PROGRAM_RUN
- timestamp: ISO 8601 with milliseconds
- className: The class involved, if any
- details: Extra values, for example message, errorCode, file and line on a compile error

### Example (shortened)

```json
{
  "schemaVersion": 1,
  "metadata": {
    "studentID": "student-a1b2c3d4",
    "sessionStart": "2026-11-12T14:00:00.000Z",
    "sessionEnd": "2026-11-12T14:20:00.000Z",
    "sessionDurationSec": 1200,
    "totalCompilations": 4,
    "successfulCompilations": 2,
    "failedCompilations": 2,
    "totalRuns": 2,
    "runtimeExceptions": 1,
    "activeTimeSec": 900,
    "idleTimeSec": 300,
    "totalEdits": 12,
    "typingCadenceCpm": 85.5,
    "averageCompileIntervalSec": 240.0
  },
  "events": [
    {
      "type": "COMPILE_ERROR",
      "timestamp": "2026-11-12T14:05:12.345Z",
      "className": "Calculator",
      "details": { "message": "';' expected", "errorCode": "MISSING_SEMICOLON", "file": "Calculator.java", "line": "7" }
    }
  ]
}
```

## PDF file

One A4 page:

- **Header:** title, the project name(s), student ID and session times.
- **Active coding time vs. idle time:** a table and a pie chart.
- **Frequency breakdown of compilation errors:** a table of error codes with count and share and a bar chart (top 5).
- **Progression timeline:** a table of when classes and methods were created and a bar chart comparing classes with methods. If there are more entries than fit, a note says how many were left out.
- **Footer:** the extension name and version.
