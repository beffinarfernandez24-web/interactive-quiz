# Interactive Console-Based Quiz Application

Third Semester B.Tech CSE | PBCST304 Object Oriented Programming

An offline Java 17+ console mini-project based on the original project report.
It retains Question, Quiz and QuizApplication and extends their functionality.
There is no GUI, Android APK, database, web application, external library or internet requirement.

## 1. Run in VS Code (Windows)

1. Extract the ZIP. Open the **InteractiveQuiz** folder using VS Code > File > Open Folder.
2. Install JDK 17 or newer if it is not installed. Open Terminal > New Terminal.
3. Check that both commands work:

   ```text
   java -version
   javac -version
   ```

4. Compile from the project root (the folder containing `sources.txt`):

   ```text
   javac --release 17 -encoding UTF-8 -d build "@sources.txt"
   ```

5. Run:

   ```text
   java -cp build QuizApplication
   ```

You can also run the included compiled JAR directly (no compilation needed):

```text
java -jar QuizApplication.jar
```

Use the VS Code **terminal**, not the Output pane. The terminal supports interactive keyboard input.
If `java` or `javac` is not recognized, install a JDK and ensure its `bin` directory is on PATH,
then restart VS Code. The Java extension is optional when running these commands manually.

## 2. Files

```text
InteractiveQuiz/
  README.md                  This setup guide
  STUDENT_GUIDE.md           Workflow, feature rules, viva questions and demo
  TEST_RESULTS.md            Tests performed and remaining limitations
  sources.txt                List of Java sources for javac
  QuizApplication.jar        Ready-to-run Java 17-compatible program
  src/
    Question.java            Individual question model
    Quiz.java                Quiz engine, scoring, explanations and challenge logic
    QuizApplication.java     Main method, menus and navigation
    Level.java               Four difficulty levels and progression helpers
    QuestionBank.java        40 MCQs, organized by level and topic
    ConsoleInput.java        Scanner, input validation and countdown input
    QuizResult.java          Attempt data, accuracy and topic analysis
    LearningProfile.java     Progress, badges, history and revision list
    ProfileStore.java        Local file saving and loading
  tests/
    QuizSelfTest.java        Java-only automated checks
  build/                     Generated when compiled (not supplied)
  data/profile.properties    Created automatically on first run
```

All Java files are in the default package for simplicity. Each public class is in its own file.
The JAR and source code are the same application. Changes to the source require recompilation;
if you run the JAR after editing, rebuild it using the command below.

```text
jar --create --file QuizApplication.jar --main-class QuizApplication -C build .
```

For a clean release, compile into an empty build directory before packaging so test classes are not included.

## 3. Main menu

1. Start Quiz - Classic, Lives Challenge, Time Challenge or Adaptive Quiz.
2. Select Quiz Level - Choose an unlocked level or return.
3. View Learning Profile - Name, history, scores, accuracy, levels, badges, weak topics and pending mistakes.
4. Performance Analysis - Latest report or cumulative topic analysis and history.
5. Mistake Revision Mode - List and reattempt previously incorrect questions.
6. View Achievement Badges - Locked/unlocked state and conditions.
7. Exit - Save progress and close.

## 4. Local data and limitations

- One local profile per working folder. Start the program from the same folder each time to retain progress.
- The file `data/profile.properties` is created and automatically updated after each attempt or revision.
- The first run asks for a name. Later runs greet the stored name.
- To create a separate fresh demo profile, close the program and rename the `data` folder to a backup name.
  Restore the original folder afterwards if needed. Do not edit the save file while the program is running.
- Do not run multiple instances against the same profile. No multi-user login is provided.
- A quiz interrupted by closing the terminal before a result is generated is not saved.
- No Android app or GUI is provided because the assignment explicitly specifies a terminal interface.
- The timer prints a countdown at five-second intervals; a Windows/VS Code terminal may echo partially
  typed text on the same line as a notice. The timer still runs and the program does not require Enter to expire.
  After expiry, press Enter on an empty line to return to the menu (late answers are ignored).

## 5. Run automated checks (optional)

Compile the main source first, then:

```text
javac --release 17 -encoding UTF-8 -cp build -d build tests/QuizSelfTest.java
java -cp build QuizSelfTest
```

Expected output: `PASS: 68 checks.` See TEST_RESULTS.md for test scope.
