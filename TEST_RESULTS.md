# Verification results

## Environment

- OpenJDK 21.0.12.1, Linux build environment.
- Compiled using `javac --release 17 -encoding UTF-8 -d build @sources.txt`.
- Created executable JAR with `QuizApplication` as its main class.
- Java 17 compatibility targeted at compile time (no external dependencies).

## Results

| Test area | Observed result |
| --- | --- |
| Source compilation and executable JAR | Pass |
| Java-only automated self-test | PASS: 68 checks |
| 40 unique questions, difficulty selection and topic coverage | Pass |
| Input validation for text, zero and out-of-range input | Pass |
| Classic quiz and perfect-score badge | Pass |
| Level progression and locked level rejection | Pass |
| Three wrong answers exhaust lives | Pass |
| Timed correct answers earn bonus points | Pass |
| Actual timeout with no submitted input (one-second test deadline) | Pass |
| Late answer ignored before returning to menu | Pass |
| Badge conditions including Master and Consistent Learner | Pass |
| Adaptive level increases and decreases after two qualifying attempts | Pass |
| Revision clears correctly answered mistakes | Pass |
| Topic analysis, accuracy and score calculations | Pass |
| File persistence and corrupt-profile handling | Pass |
| Interactive JAR session through menus, scoring, revision, timed challenge and reload | Pass |

The interactive JAR test was run in a fresh temporary working directory and included a second
process launch to confirm persistent progress. The ZIP contains no test user's data.

## Limits of verification

The application has not been run on a physical Windows computer or in VS Code itself. It uses
standard Java console and file APIs and compiles to Java 17 bytecode, but the Windows terminal
experience should be checked during the student's own demonstration. The no-input timeout test
uses a one-second deadline through the same quiz engine; the normal application uses 60 seconds.
There is no external database, GUI, network service or Android application.
