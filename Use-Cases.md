# Use Cases

*Use Case 1: Anushka Dwarika. 
Use Case 2: Haeley Parbhoo. 
Use Case 3: Reinaldo Singh.*

These use cases show the extension being used to collect telemetry for three different kinds of student submission, at three levels of activity. Each one ends with the recommendation a lecturer could make from the reports.

- **Use Case 1, low activity:** a fully correct submission, with 10 events, 1 compile (0 failed), 40 edits and active 100% of the time.
- **Use Case 2, medium activity:** a partially correct submission, with 16 events, 2 compiles (1 failed), 37 edits and active 50% of the time.
- **Use Case 3, high activity:** a completely incorrect submission, with 16 events, 3 compiles (3 failed), 49 edits and active 100% of the time.

The figures come from the sample reports in test-data/sample-output. **Activity level** means how much the student had to do to reach the end of the session: how many events, compiles and edits it took and how much of the time was spent working.

Each use case is one BlueJ session: start BlueJ, do the steps, then close BlueJ. The JSON and PDF are written when BlueJ closes and saved in that use case's project folder, named for example UseCase1-telemetry-<date>-<time>.pdf. The code for each use case is in the repository's test-data/projects folder and the expected reports are in test-data/sample-output.

---

## Use Case 1: Low activity (fully correct submission)

**Student behaviour:** writes a class that compiles first time and runs without problems.

1. Start BlueJ and create a new project called UseCase1.
2. Create a class Greeter and replace its code with:

```java
public class Greeter {
    private String name;

    public Greeter(String name) {
        this.name = name;
    }

    public String greet() {
        return "Hello, " + name + "!";
    }
}
```

3. Compile. It succeeds.
4. Right-click Greeter, create an object with "Class" and call greet().
5. Close BlueJ.

**Expected result**

- **PDF, activity**: Almost all of the time is active
- **PDF, errors**: "No compilation errors were recorded in this session."
- **PDF, timeline**: Greeter created, then the method greet
- **JSON**: totalCompilations 1, successfulCompilations 1, failedCompilations 0, runtimeExceptions 0

**What the telemetry tells us:** a short session (72 seconds in the sample) with only 10 events. One compile which succeeded, two runs with no exceptions and no idle time.


---

## Use Case 2: Medium activity (partially correct submission)

**Student behaviour:** makes a mistake, fixes it, then hits a runtime exception.

1. Start BlueJ and create a new project called UseCase2.
2. Create a class Calculator with this code. The missing semicolon is on purpose:

```java
public class Calculator {
    public int add(int a, int b) {
        return a + b
    }

    public int divide(int a, int b) {
        return a / b;
    }
}
```

3. Compile. BlueJ shows ';' expected.
4. Add the semicolon and compile again. It succeeds.
5. Wait a little over a minute without touching anything, to create some idle time.
6. Create a Calculator object. Call add(2, 3), then divide(5, 0) which throws an ArithmeticException.
7. Close BlueJ.

**Expected result**

- **PDF, activity**: A visible idle slice in the pie chart from the pause
- **PDF, errors**: One error: MISSING_SEMICOLON
- **PDF, timeline**: Calculator created, then add and divide
- **JSON**: failedCompilations 1, successfulCompilations 1, runtimeExceptions 1 and a COMPILE_ERROR event with its message, errorCode, file and line

**What the telemetry tells us:** a moderate session with 16 events. The syntax error was fixed quickly (the second compile came 11 seconds after the first) but the student was idle for about half of the session and the code still threw an ArithmeticException when dividing by zero.


---

## Use Case 3: High activity (completely incorrect submission)

**Student behaviour:** never gets the class to compile.

1. Start BlueJ and create a new project called UseCase3.
2. Create a class Broken with this code. It has three different mistakes:

```java
public class Broken {
    private int total;

    public void setTotal() {
        total = "ten";
    }

    public void addOne() {
        total = total + count;
    }

    public int getTotal() {
    }
}
```

3. Compile. BlueJ shows the first error, incompatible types.
4. Delete the line total = "ten"; and compile. BlueJ now shows cannot find symbol.
5. Delete the line total = total + count; and compile. BlueJ now shows missing return statement.
6. Close BlueJ without fixing it.

**Expected result**

- **PDF, errors**: Three error types, INCOMPATIBLE_TYPES, CANNOT_FIND_SYMBOL and MISSING_RETURN, each with a bar
- **PDF, timeline**: Broken created, but no methods, because methods are only read from a class that compiles
- **JSON**: totalCompilations 3, failedCompilations 3, successfulCompilations 0, totalRuns 0

**What the telemetry tells us:** the busiest session, with the most edits (49) and every second spent active, but no compile ever succeeded and the code never ran. Each fix only revealed a different error, across three different error types.

---

## How the recommendations were made

The extension does not write the recommendations itself. A lecturer reads them from the reports using these signals:

- **No errors, few compiles, all active**: Ready for harder work
- **Errors fixed quickly, but runtime exceptions**: Needs practice with testing and input checking
- **Large idle share**: May be stuck or distracted worth a check-in
- **Many failed compiles, several error types, no runs**: Needs direct support on the error types shown

---

## Crash recovery (optional extra)

Work for over two minutes, then end BlueJ from Task Manager instead of closing it. The next time BlueJ starts telemetry-backup.json is renamed to telemetry-recovered-<date-time>.json so the data is not lost.
