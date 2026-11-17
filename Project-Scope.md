# Project Scope

*Written by: Anushka Dwarika, Haeley Parbhoo, Reinaldo Singh*

## What the extension tracks

The extension only tracks IDE state changes that the BlueJ Extensions API exposes:

- **Projects:** opened and closed.
- **Classes:** created, modified, renamed and deleted and new methods defined.
- **Compilation:** each compile the student starts, with its start, success or failure.
- **Compilation errors:** each error is stored with its message, an error code, the file, the line number and a timestamp, so errors can be grouped by type.
- **Program runs:** each run, any runtime exception and a short summary of the run.
- **Editing:** edit events, used to work out typing cadence and edit frequency.

Every event has a millisecond timestamp. A gap of more than 60 seconds between events counts as idle time.

## What the extension ignores

Keystroke content, window layout changes and compiler warnings.

## Outputs

- **JSON file:** session metadata and the full event log (see [Report Formats](Report-Formats)).
- **PDF file:** one page with three sections, each shown as a table and a chart:
  1. Active coding time versus idle time, with a pie chart.
  2. Frequency breakdown of compilation errors by type, with a bar chart.
  3. Progression timeline of when classes and methods were created, with a bar chart comparing the two.

The reports are written when BlueJ closes, or at any time from **Tools > Export Telemetry Report**. See [Setup and Running](Setup-and-Running) for where they are saved.

## Keeping BlueJ responsive

Each BlueJ listener only creates an event object, wraps it in a command, adds it to a thread-safe queue and returns straight away. One background worker thread does the slower work: it updates the session, saves a JSON backup every two minutes and generates the reports so the editor never freezes. Each BlueJ launch is one session. When BlueJ closes terminate() ends the session, writes the final JSON and PDF and stops the worker thread. If BlueJ closes unexpectedly the latest backup is recovered the next time BlueJ starts.
