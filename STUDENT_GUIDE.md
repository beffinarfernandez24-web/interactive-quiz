# Student guide and viva preparation

## A. Project in simple words

The application presents multiple-choice Java questions in the terminal. A learner selects an
answer using a number from 1 to 4. The program checks the answer, displays feedback and an
explanation, and calculates a score. It also saves progress locally and supports advanced quiz modes.

The project follows the three-class input-process-output model in Chapter 4 of the original
report, and keeps the five original Java questions in the Beginner question bank. The extra
classes separate responsibilities rather than putting all features inside the main method.

## B. Class responsibilities

| Class | Purpose | Important methods / fields |
| --- | --- | --- |
| Question | Stores one question, four options, correct answer, ID, topic, difficulty and explanation. | Constructor, getters, getCorrectOption() |
| Quiz | Displays questions and evaluates user responses. Manages score, lives and deadline. | start(), score, Mode |
| QuizApplication | Main method and menu controller. Connects profile, quiz, and file handling. | main(), run(), startQuiz(), revision() |
| Level | Enum representing Beginner, Intermediate, Expert, Master. | next(), previous() |
| QuestionBank | Stores all question objects and selects a random five at the chosen difficulty. | select(), find(), all() |
| ConsoleInput | Reads input using one Scanner and checks its validity; supports timed input. | readChoice(), readTimedAnswer() |
| QuizResult | Stores a snapshot of an attempt and calculates accuracy, score and topic totals. | correct(), accuracy(), display() |
| LearningProfile | Tracks name, history, current and adaptive levels, mistakes and badges. | record(), show(), showBadges() |
| ProfileStore | Saves the profile to a local Properties file and loads it again. | save(), load() |

## C. How the nine features work

1. **Levels** - Four tiers with ten questions per tier. A normal attempt samples five unique
   questions, including at least one from each of the three topics (Java Basics, OOP, Java Core).
   A complete quiz with at least four correct answers unlocks the next tier if it was taken at the
   highest unlocked tier. Lower tiers remain available. Bonus points do not influence progression.
2. **Badges** - First Victory: pass a full quiz. Perfect Score: answer all five correctly.
   Quick Thinker: pass a full timed quiz within 25 seconds. Consistent Learner: finish at least
   three full quizzes (regardless of score). Master Achiever: pass a full Master quiz. Badges
   are awarded after the actual conditions are satisfied and remain unlocked. Revision cannot earn them.
3. **Lives** - Lives Challenge begins with three lives. Every wrong valid answer subtracts one.
   If the third wrong answer occurs, the quiz stops immediately. Invalid input does not cost a life.
4. **Time** - Time Challenge has a 60-second total countdown for five questions. The deadline uses
   System.nanoTime() to measure elapsed time. Each correct answer submitted before the deadline earns
   one additional point. When the deadline passes, the current unanswered question is not scored,
   the attempt ends and the report appears without needing to press Enter. A single Scanner reader
   thread sends input to a BlockingQueue. The main thread uses a timed poll instead of blocking on
   Scanner.nextLine(). Invalid input still consumes time. Countdown notices appear every five seconds
   while waiting; remaining time also appears on each question. Press an empty Enter after timeout.
5. **Analysis** - Report shows attempted, correct, incorrect, unanswered, accuracy, base and bonus
   score, elapsed seconds, and topic performance. Accuracy = correct / submitted answers * 100;
   with zero submissions it is displayed as 0%. Strong topics are >=80%; weak topics are <60%;
   developing topics are 60% to below 80%. Untested topics are not classified. The pass criterion is
   separate: all five must be attempted and at least four must be correct. Early-ended attempts are
   included in history but not counted as completed quizzes.
6. **Mistake revision** - Each wrong submitted answer adds its stable question ID to a set.
   The revision menu lists pending questions and lets the learner answer them again. It always
   displays the correct option and explanation. Correct revision removes the ID; incorrect revision
   leaves it pending. An ordinary correct answer does not clear a previously pending mistake.
   Unanswered timed questions are not mistakes. Revision updates the save file and shows a report,
   but does not inflate regular quiz scores, badges, history or cumulative accuracy.
7. **Adaptive difficulty** - Starts at Beginner independently of the manually selected level.
   Two successive adaptive attempts at the same difficulty with a full pass move it up one tier,
   provided that tier is unlocked. Two successive adaptive attempts at the same difficulty with
   fewer than 60% of all planned questions correct move it down one tier. Otherwise it remains the
   same. Beginner/Master are the limits; an adaptive quiz never bypasses locked tiers. Classic,
   timed and lives quizzes can unlock tiers, but do not directly change adaptive difficulty.
8. **Explanations** - Each question contains a short explanation. Every submitted answer displays
   feedback and explanation. Wrong answers also display the correct option; revision displays it
   regardless of outcome. This makes the quiz a learning tool rather than only a test.
9. **Learning profile** - Name, attempt history, highest total score, average accuracy, completed
   count, level, badges, weak topics and revision questions are available from the profile menu.
   The average is the arithmetic mean of regular attempt accuracies; highest score includes timed
   bonus, so its maximum is 10 instead of 5. The local Properties file saves question IDs, answer
   outcomes, timestamps and attempt details, plus pending mistakes. On reload, the program replays
   the recorded history to reconstruct the same levels, badge awards, and adaptive state. No external
   database is used.

## D. Java concepts

- **Class and object:** Question is a class; each question in the bank is an object.
- **Constructor:** Question initializes its fields and checks answer range and option count.
- **Encapsulation:** Private fields and public getters control access; option arrays are cloned to
  prevent outside code from changing the original question.
- **Methods:** start(), record(), save() and other methods divide the program into smaller tasks.
- **Arrays:** String[] stores exactly four options; an int[] holds topic attempt/correct counts.
- **Collections:** ArrayList stores questions and history; LinkedHashSet stores unique pending IDs;
  Map stores submitted outcomes; EnumSet stores badges.
- **Enum:** Level, Mode and Badge restrict values to a known set of constants.
- **Loops and conditionals:** for loops display questions; while loops keep menus active and validate input;
  if statements decide correctness, badge eligibility and progression; switch routes menu choices.
- **Exception handling:** NumberFormatException handles invalid numbers; IOException handles file failures.
- **File handling:** Properties, Files and streams write and read local progress. A temporary file is used
  before replacing the saved file to reduce the risk of incomplete writes.
- **Threading:** A daemon reader thread uses Scanner; the main thread waits for queued input up to a deadline.
  This is the most advanced part. The actual quiz and all profile changes run on the main thread.

## E. Program workflow

```text
START
  |
  v
Load existing profile OR ask for name and create profile
  |
  v
MAIN MENU <----------------------------------------+
  |                                                |
  +--> Start quiz --> Select mode --> Choose questions
  |                       |                        |
  |                       v                        |
  |                  Display question              |
  |                       |                        |
  |                 Read/validate input             |
  |                       |                        |
  |                Correct? Update score            |
  |                  or record mistake              |
  |                       |                        |
  |                Show explanation                |
  |                       |                        |
  |                More questions? ---- Yes --> Repeat
  |                       | No / challenge ended   |
  |                Update profile, badges, levels   |
  |                Save file and show report ------+
  |                                                |
  +--> Select level / Profile / Analysis / Badges ---+
  +--> Revision --> Reattempt --> Save ------------+
  +--> Exit --> Save --> STOP
```

## F. Suggested demonstration

1. Run the program, enter a demo name, and show the seven main menu options.
2. Select level menu. Show that Intermediate, Expert and Master are initially locked.
3. Start Classic. Enter `abc`, then `0`, then `5` to demonstrate validation. Answer four or five
   correctly to unlock Intermediate and earn First Victory. If all are correct, Perfect Score also unlocks.
4. Select Beginner again and start Lives Challenge. Deliberately answer three questions incorrectly.
   Show the lives decreasing and the challenge ending, including the performance report.
5. Open Mistake Revision Mode, answer a pending question correctly and show that it is removed.
6. Start Time Challenge and either answer quickly for bonus points, or allow the 60 seconds to expire
   without pressing Enter. The report is printed automatically. Press an empty Enter to return after timeout.
7. Start two Adaptive Beginner quizzes and pass both. Show difficulty moving to Intermediate. Then
   complete two Intermediate adaptive attempts with fewer than three correct each to show it decreasing.
8. View the learning profile, history, analysis and achievement badge menu.
9. Exit and relaunch from the same directory. Show that the name, progress, badges and pending questions persist.

Questions are shuffled, so learn their concepts rather than memorizing an answer sequence. You can inspect
QuestionBank.java to prepare for the demo. No special demo bypass or fake achievement data is included.

## G. Viva questions with answers

**1. What is the aim of the project?** To conduct interactive multiple-choice quizzes, evaluate answers,
provide learning feedback and retain learner progress in an offline Java console program.

**2. Why use Java?** Java supports OOP, standard libraries for input and files, and portable execution through the JVM.

**3. What is the difference between JDK and JVM?** The JDK contains development tools such as javac and
an execution environment. The JVM executes compiled Java bytecode.

**4. Why are the original three classes separate?** Question stores data, Quiz handles the quiz engine,
and QuizApplication handles menus and coordinates the other classes. This improves modularity.

**5. Where is encapsulation used?** Question's private fields are exposed through getters, and its options
array is copied to prevent outside mutation.

**6. What is a constructor?** A special class member invoked when an object is created. It initializes the object.

**7. Why use an ArrayList instead of a fixed array for questions?** It can store a variable number of question
objects and can grow when the bank is expanded. A fixed array is suitable for the four options per question.

**8. Why use a Set for mistakes?** A set prevents duplicate question IDs if the same question is answered incorrectly repeatedly.

**9. What is input validation?** Checking that the input can be parsed as an integer and is within the expected range.
The program retries invalid input rather than terminating.

**10. How are scores calculated?** One point for every correct answer. In timed mode, each correct answer submitted
before the deadline adds one bonus point. Wrong and unanswered questions earn zero.

**11. How is level progression decided?** Complete all five questions at the highest unlocked tier with at least four correct.

**12. What is adaptive difficulty?** It adjusts the tier after two successive high or low adaptive performances at the same tier.
It uses actual quiz results rather than random difficulty changes.

**13. Why use System.nanoTime()?** It is appropriate for measuring elapsed time and is not affected by wall-clock changes.
Only differences between nanoTime values are meaningful.

**14. Why is a separate reader thread necessary?** Scanner normally blocks while waiting for a line. A separate daemon
thread reads lines, and the main thread can wait with a deadline so a timed quiz can end without input.

**15. What is BlockingQueue?** A thread-safe queue that transfers submitted keyboard lines from the reader to the main thread.
The timed poll waits only up to the specified duration.

**16. What is a daemon thread?** A background thread that does not keep the JVM alive after other non-daemon threads finish.
This allows the application to exit even if Scanner is waiting for keyboard input.

**17. How does persistence work without MySQL?** The Java Properties class writes a local key-value text file containing the
name, history and pending IDs. ProfileStore loads it, and LearningProfile reconstructs progress from history.

**18. Why use stable question IDs?** Saved mistakes and answer outcomes can identify their questions even if the bank order is shuffled.

**19. What is the accuracy formula?** Correct answers divided by submitted answers, multiplied by 100. Unanswered questions
are shown separately and cannot satisfy the pass criterion.

**20. What is exception handling?** Using try/catch to recover from problems, such as non-numeric input or file errors.

**21. Is inheritance used in this project?** The project mainly uses composition and encapsulation; no custom inheritance hierarchy
is necessary. The Level enum overrides toString(), and EndOfInput extends RuntimeException.

**22. What are the limitations?** One local profile, fixed question bank in source code, no GUI, no database, and no concurrent users.
These choices fit the original console-project scope.

**23. What improvements could be added later?** A larger file-based question bank, more categories, multiple local profiles,
and a configurable timer. A GUI would require a separate change in project scope.

**24. How do you run the project?** Compile the nine source files using javac and run QuizApplication using java, or run the
included JAR with `java -jar QuizApplication.jar`.

## H. Short presentation explanation

Our Interactive Console-Based Quiz Application is an offline Java program that uses a modular
object-oriented design. The Question class stores each MCQ, the Quiz class controls answer evaluation
and scoring, and QuizApplication manages navigation. We extended the original report with four
progressive levels, badges, lives, a countdown challenge, topic analysis, mistake revision, adaptive
difficulty, answer explanations and a persistent learning profile. The application uses the Scanner
class, Java collections and local file handling, and runs in the VS Code terminal without external
libraries or a database. Each feature is connected to the actual quiz results.

Use this guide to understand and independently demonstrate the code; adjust the presentation to reflect
your own group's work and follow your institution's requirements for acknowledging assistance.
