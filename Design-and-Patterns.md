# Design and Patterns

*Written by: Anushka Dwarika (Command pattern), Haeley Parbhoo (Observer pattern), Reinaldo Singh (Template Method pattern) and the overview and SOLID sections were written together.*

This page shows how the extension is put together, where each design pattern is used and how the code follows the SOLID principles. Class and method names link to their pages in the [API documentation](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/index.html).

**Diagram notation (UML class diagrams):**

- **hollow triangle, solid line**: inheritance (extends)
- **hollow triangle, dashed line**: realization (implements)
- **filled diamond**: composition (the owner creates and owns the part)
- **hollow diamond**: aggregation (the owner holds a collection of parts)
- **plain arrow, solid line**: association (keeps a reference in a field)
- **plain arrow, dashed line**: dependency (creates or uses, without keeping it)

<<interface>> and <<abstract>> mark interfaces and abstract classes, + is public, - is private, # is protected, and a method ending in * is abstract.

---

## 1. Overall design

### How an event moves through the system

1. BlueJ calls one of our listeners on its screen thread, for example when a compile fails.
2. The listener asks [TelemetryEventFactory](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryEventFactory.html) for a TelemetryEvent, wraps it in a command and submits it to the queue. It then returns straight away. **(Command pattern)**
3. The [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html) worker thread takes the command off the queue and runs it. The command calls [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html).
4. The recorder publishes the event to [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html), which notifies every observer: [TelemetrySession](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySession.html) stores it and [BackupObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html) saves a backup if two minutes have passed. **-Observer pattern**
5. When the student exports or closes BlueJ, [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html) runs each report generator. [StatisticsCalculator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/StatisticsCalculator.html) works out the numbers and the JSON and PDF are built by the same fixed steps. **-Template Method pattern**
[TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html) creates all of these objects and connects them. [TelemetryExtension](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/TelemetryExtension.html) is the BlueJ entry point that starts and stops the service.

### Class diagram: whole system

The diagram shows the main classes of each package and how they connect. Small helper classes (for example PdfCanvas, Timestamps and the statistics value classes) are left out to keep it readable; every class is listed on [Code Documentation](Code-Documentation).

![Class diagram of the whole system](images/overall-class-diagram.png)

### Package responsibilities

- [bluej](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/package-summary.html) (Anushka Dwarika): The only code that talks to BlueJ: entry point, listeners, menu.
- [command](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/package-summary.html) (Anushka Dwarika): Command pattern: commands, queue and worker thread.
- [model](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/model/package-summary.html) (Anushka Dwarika): The event model shared by every package.
- [core](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/package-summary.html) (Haeley Parbhoo): Observer pattern and event recording.
- [analytics](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/package-summary.html) (Haeley Parbhoo): Every statistic in the reports.
- [report](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/package-summary.html) (Reinaldo Singh): Template Method pattern: JSON and PDF reports, backup.
- [root package](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/package-summary.html) (Reinaldo Singh): TelemetryService (wiring) and LogErrorHandler.

---

## 2. Command pattern

*Author: Anushka Dwarika. Package: [command](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/package-summary.html), with the clients in [bluej](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/package-summary.html).*

**Problem.** BlueJ calls our listeners on its own screen (JavaFX) thread. If a listener did slow work there, such as writing a backup or a PDF the editor would freeze while the student was typing.

**Solution.** Each request is turned into an object. A listener only builds a command and hands it to a queue. One background worker thread takes the commands off the queue and runs them in order.

### Class diagram: Command pattern

![Class diagram of the Command pattern](images/command-pattern.png)

### Where it is applied

- **Command interface**: [Command](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/Command.html), one method [execute()](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/Command.html#execute%28%29)
- **Concrete commands**: [RecordEventCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html), [EditCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/EditCommand.html), [ClassStateCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassStateCommand.html), [ClassRenamedCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassRenamedCommand.html), [ClassDeletedCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ClassDeletedCommand.html), [BaselineClassesCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/BaselineClassesCommand.html), [ProjectOpenedCommand] (https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ProjectOpenedCommand.html), [ExportReportsCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ExportReportsCommand.html), [EndSessionCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/EndSessionCommand.html), [StopCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/StopCommand.html)
- **Invoker**: [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html), behind the [CommandQueue](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/CommandQueue.html) interface
- **Receivers**: [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html), [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html), [BackupStore](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupStore.html)
- **Clients**: The four listeners in [bluej](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/package-summary.html), and [TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html) for start, export and shutdown

### Annotated code

**A listener (client) only builds and submits a command.** From [CompileTelemetryListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/CompileTelemetryListener.html):

```java
@Override
public void compileError(CompileEvent event) {
    if (event.isUserGeneratedCompilation()) {  // (1)
        record(context.getFactory().compileError(firstFileName(event),
                event.getErrorLineNumber(), event.getErrorMessage()));
    }
}

private void record(TelemetryEvent event) {
    context.submit(new RecordEventCommand(context.getRecorder(), event));  // (2)
}
```

1. [compileError](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/CompileTelemetryListener.html#compileError%28bluej.extensions2.event.CompileEvent%29) ignores compiles BlueJ starts by itself, so only the student's own compiles are counted.
2. The listener creates a [RecordEventCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html) and submits it through [ListenerContext](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ListenerContext.html). It never touches files or the session, so it returns at once.

**A concrete command holds its receiver and its data.** From [RecordEventCommand](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html):

```java
public class RecordEventCommand implements Command {
    private final TelemetryRecorder recorder;  // (1)
    private final TelemetryEvent event;  // (2)

    @Override
    public void execute() {
        recorder.record(event);  // (3)
    }
}
```

1. [recorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html#recorder) is the receiver that does the real work.
2. [event](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html#event) is the request's data, fixed when the command is created.
3. [execute()](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/RecordEventCommand.html#execute%28%29) is called later, on the worker thread.

**The invoker queues commands and runs them on one worker thread.** From [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html):

```java
private final BlockingQueue<Command> queue = new LinkedBlockingQueue<Command>();  // (1)

@Override
public synchronized boolean submit(Command command) {
    if (!accepting) {
        return false;  // (2)
    }
    return queue.offer(command);  // (3)
}

private void runSafely(Command command) {
    try {
        command.execute();  // (4)
    } catch (Exception e) {
        errorHandler.handle(e);  // (5)
    }
}
```

1. [queue](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html#queue) is thread-safe, so BlueJ's thread can add while the worker removes.
2. After [shutdown](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html#shutdown%28long,java.util.concurrent.TimeUnit%29) starts, new commands are refused.
3. [submit](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html#submit%28comp3607.group10.telemetry.command.Command%29) uses offer, which never blocks the caller.
4. [runSafely](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html#runSafely%28comp3607.group10.telemetry.command.Command%29) runs each command without knowing which kind it is.
5. A failing command is passed to the [ErrorHandler](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ErrorHandler.html) and the worker carries on with the next one.

### Benefits

- **BlueJ never freezes.** The screen thread only creates an object and adds it to a queue.
- **Events are kept in order.** One worker runs the commands one at a time, so the session log matches what the student did.
- **One failure does not stop recording.** Each command is run inside its own try.
- **Easy to extend and test.** A new kind of work is a new Command class. The listener tests swap the invoker for a simple queue that collects commands, so they run without threads.

---

## 3. Observer pattern

*Author: Haeley Parbhoo. Package: [core](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/package-summary.html), with one observer in [report](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/package-summary.html).*

**Problem.** When an event is recorded, more than one part of the system must react: the session log must store it and the backup must check whether two minutes have passed. If the recorder called each of these directly it would need to change every time a new reaction was added.

**Solution.** [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html) is the subject. Observers register with it once and it notifies all of them of every new event. The recorder only knows the [TelemetrySubject](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySubject.html) interface.

### Class diagram: Observer pattern

![Class diagram of the Observer pattern](images/observer-pattern.png)

### Where it is applied

- **Subject interface**: [TelemetrySubject](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySubject.html)
- **Concrete subject**: [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html)
- **Observer interface**: [TelemetryObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryObserver.html), one method [update(TelemetryEvent)](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryObserver.html#update%28comp3607.group10.telemetry.model.TelemetryEvent%29)
- **Concrete observers**: [TelemetrySession](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySession.html) (stores the event log), [BackupObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html) (saves the backup every two minutes)
- **Publisher**: [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html) calls notifyObservers
- **Set-up**: [TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html) registers the observers when the service is created

### Annotated code

**The subject keeps a list of observers and notifies each one.** From [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html):

```java
public class TelemetryHub implements TelemetrySubject {
    private final List<TelemetryObserver> observers = new ArrayList<TelemetryObserver>();  // (1)

    @Override
    public void notifyObservers(TelemetryEvent event) {
        for (TelemetryObserver observer : observers) {
            observer.update(event);  // (2)
        }
    }
}
```

1. [observers](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html#observers) holds the interface type, so any observer can be added.
2. [notifyObservers](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html#notifyObservers%28comp3607.group10.telemetry.model.TelemetryEvent%29) calls update on each one without knowing what it does.

**The recorder publishes through the interface.** From [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html):

```java
private final TelemetrySubject hub;  // (1)

public void record(TelemetryEvent event) {
    flushEdits();  // (2)
    hub.notifyObservers(withCompileInterval(event));  // (3)
}
```

1. [hub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html#hub) is typed as the interface, not as TelemetryHub.
2. Any unfinished edit burst is published first, so events stay in time order.
3. [record](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html#record%28comp3607.group10.telemetry.model.TelemetryEvent%29) adds the time since the previous compile to compile events, then publishes.

**Two concrete observers react in different ways.** From [TelemetrySession](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySession.html) and [BackupObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html):

```java
// TelemetrySession
@Override
public void update(TelemetryEvent event) {
    events.add(event);  // (1)
}

// BackupObserver
@Override
public void update(TelemetryEvent event) {
    long now = clock.nowMillis();
    if (now - lastBackupMillis < intervalMillis) {
        return;  // (2)
    }
    lastBackupMillis = now;
    try {
        store.save(session, now);  // (3)
    } catch (IOException e) {
        errorHandler.handle(e);
    }
}
```

1. [TelemetrySession.update](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetrySession.html#update%28comp3607.group10.telemetry.model.TelemetryEvent%29) adds the event to the log.
2. [BackupObserver.update](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html#update%28comp3607.group10.telemetry.model.TelemetryEvent%29) does nothing until [intervalMillis](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html#intervalMillis) (two minutes) has passed.
3. It then saves the whole session through [BackupStore](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupStore.html). A failed backup is reported, not thrown, so other observers are not affected.

**Observers are registered once, when the service is created.** From [TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html):

```java
hub.register(session);
hub.register(new BackupObserver(backupStore, session, clock, backupIntervalMillis, logger));
```

### Benefits

- **Loose coupling.** The recorder does not know who is listening. It only knows the TelemetrySubject interface.
- **Easy to extend.** A new reaction to events, such as a live dashboard, is a new observer class plus one register call, with no change to the recorder.
- **Easy to test.** The tests register a RecordingObserver that simply collects the events it receives.

---

## 4. Template Method pattern

*Author: Reinaldo Singh. Package: [report](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/package-summary.html).*

**Problem.** The JSON and PDF reports follow the same steps: work out the statistics, build the document, save it without leaving a half-written file and clean up if something fails. Only the document differs. Writing the steps twice would mean two copies of the same logic that could drift apart.

**Solution.** [AbstractReportGenerator<D>](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html) has a final method, [generate](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#generate%28comp3607.group10.telemetry.core.TelemetrySession,long,java.nio.file.Path%29), that fixes the order of the steps. The subclasses fill in only the steps that differ. The type parameter D is the kind of document each subclass builds.

### Class diagram: Template Method pattern

![Class diagram of the Template Method pattern](images/template-method-pattern.png)

### Where it is applied

generate() runs these steps in order:

1. **Calculate the statistics.** Done once by [AbstractReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html) itself.
2. [createDocument](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#createDocument%28comp3607.group10.telemetry.analytics.SessionStatistics%29) (abstract). The JSON report starts an empty JsonObject with schemaVersion; the PDF starts a new one-page PdfCanvas with its title.
3. [addSummary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#addSummary%28D,comp3607.group10.telemetry.analytics.SessionStatistics%29) (abstract). JSON adds the metadata block. PDF draws the header and the activity section.
4. [addDetails](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#addDetails%28D,comp3607.group10.telemetry.analytics.SessionStatistics,java.util.List%29) (abstract). JSON adds the events list sorted by time; PDF draws the error section and the timeline.
5. [addFooter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#addFooter%28D,comp3607.group10.telemetry.analytics.SessionStatistics%29) (hook, does nothing unless overridden). Only the PDF uses it, to print the extension name and version.
6. [save](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#save%28D,java.nio.file.Path%29) (abstract). Gson writes the JSON file; PDFBox writes the PDF.
7. [close](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#close%28D%29) (hook). Only the PDF uses it, to close the document.
8. **Move the temporary file into place.** Done by [AbstractReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html), so a half-written report is never left behind.

### Annotated code

**The template method fixes the order of the steps.** From [AbstractReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html):

```java
@Override
public final Path generate(TelemetrySession session, long endMillis, Path target) throws IOException {  // (1)
    SessionStatistics statistics = calculator.calculate(session, endMillis);  // (2)
    D document = createDocument(statistics);  // (3)
    Path temp = target.resolveSibling(target.getFileName() + ".tmp");
    try {
        addSummary(document, statistics);
        addDetails(document, statistics, session.getEvents());
        addFooter(document, statistics);  // (4)
        createParentDirectories(target);
        save(document, temp);  // (5)
        close(document);
        moveIntoPlace(temp, target);
    } catch (Exception e) {
        close(document);
        Files.deleteIfExists(temp);  // (6)
        throw new IOException("Could not write the report " + target + ": " + e.getMessage(), e);
    }
    return target;
}
```

1. final stops a subclass from changing the order of the steps.
2. The statistics are worked out once, by [calculator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#calculator), for every report type.
3. The abstract steps are filled in by each subclass.
4. addFooter is a hook: the base class version does nothing and only the PDF overrides it.
5. The document is saved to a temporary file, then [moveIntoPlace](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/AbstractReportGenerator.html#moveIntoPlace%28java.nio.file.Path,java.nio.file.Path%29) renames it, so a half-written report is never left behind.
6. If any step fails, the temporary file is deleted and one clear error is thrown.

**A subclass only fills in its own steps.** From [JsonReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonReportGenerator.html) and [PdfReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfReportGenerator.html):

```java
// JsonReportGenerator
@Override
protected void addSummary(JsonObject document, SessionStatistics statistics) {
    document.add("metadata", gson.toJsonTree(toMetadata(statistics)));  // (1)
}

// PdfReportGenerator
@Override
protected void addFooter(PdfCanvas pdf, SessionStatistics s) throws IOException {
    pdf.footerOnEveryPage("BlueJ Telemetry Extension " + pluginVersion);  // (2)
}
```

1. [JsonReportGenerator.addSummary](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/JsonReportGenerator.html#addSummary%28com.google.gson.JsonObject,comp3607.group10.telemetry.analytics.SessionStatistics%29) turns the statistics into the JSON metadata block.
2. [PdfReportGenerator.addFooter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfReportGenerator.html#addFooter%28comp3607.group10.telemetry.report.PdfCanvas,comp3607.group10.telemetry.analytics.SessionStatistics%29) overrides the hook to print the footer.

**The exporter treats every generator the same way.** From [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html):

```java
for (ReportGenerator generator : generators) {
    Path target = folder.resolve(baseName + "." + generator.fileExtension());
    written.add(generator.generate(session, endMillis, target));
}
```

[export](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html#export%28comp3607.group10.telemetry.core.TelemetrySession,long%29) names each file <project>-telemetry-<date>-<time> and saves it in the BlueJ project folder.

### Benefits

- **No duplicated logic.** The safe-saving and clean-up steps are written once and shared.
- **Both reports always behave the same way.** Neither can skip the temporary file or the clean-up.
- **Easy to extend.** A new format such as CSV only needs a new subclass and one line in TelemetryService.

---

## 5. SOLID principles

### Single Responsibility Principle

Each class has one reason to change.

- [ErrorCodeClassifier](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ErrorCodeClassifier.html) only maps compiler messages to error codes.
- [StatisticsCalculator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/analytics/StatisticsCalculator.html) only works out numbers; it never draws or saves anything.
- [BackupStore](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupStore.html) only writes, deletes and recovers the backup file, while [BackupObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/BackupObserver.html) only decides *when* to back up.
- [PdfCanvas](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfCanvas.html) only draws on the page, while [PdfReportGenerator](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/PdfReportGenerator.html) decides *what* goes on it.

### Open/Closed Principle

The code can be extended without editing classes that already work.

- A new report format is a new subclass of AbstractReportGenerator; [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html) does not change.
- A new reaction to events is a new TelemetryObserver; [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html) does not change.
- A new kind of background work is a new Command; [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html) does not change.

### Liskov Substitution Principle

A subclass or implementation can be used anywhere its parent type is expected, without the caller noticing.

- [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html) holds a List<ReportGenerator> and calls generate and fileExtension on each item. JsonReportGenerator and PdfReportGenerator both keep the same promise: write a complete file at the given path and return it, or throw IOException.
- [TelemetryHub](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryHub.html) calls update on any TelemetryObserver. Neither TelemetrySession nor BackupObserver throws from update; the backup reports its own errors instead.
- [TelemetryInvoker](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/TelemetryInvoker.html) runs any Command the same way.
- The tests replace [SystemClock](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/SystemClock.html) with a ManualClock, and the real queue with a collecting queue. The classes under test behave the same, which is what makes the tests valid.
- PdfReportGenerator overrides the addFooter and close hooks, but only adds to them; it does not change what generate promises.

### Interface Segregation Principle

Interfaces are small, so no class has to implement methods it does not need.

- [Command](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/Command.html) has only execute(), [TelemetryObserver](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryObserver.html) has only update(), [Clock](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/Clock.html) has only nowMillis(), [ErrorHandler](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/ErrorHandler.html) has only handle(), and [ReportsWrittenListener](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/ReportsWrittenListener.html) has only reportsWritten().
- The listeners see the invoker only as a [CommandQueue](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/command/CommandQueue.html) with submit, not its start and shutdown methods.

### Dependency Inversion Principle

High-level classes depend on interfaces, not on concrete classes.

- [TelemetryRecorder](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/core/TelemetryRecorder.html) depends on TelemetrySubject, not TelemetryHub.
- [ListenerContext](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/bluej/ListenerContext.html) depends on CommandQueue, not TelemetryInvoker.
- [ReportExporter](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/report/ReportExporter.html) depends on ReportGenerator, not on the JSON or PDF class.
- Time comes from the Clock interface and errors go to the ErrorHandler interface. [TelemetryService](https://anushkad-code.github.io/COMP3607_group10_bluej-telemetry/apidocs/comp3607/group10/telemetry/TelemetryService.html) is the one place that chooses the concrete classes and passes them in through constructors.
