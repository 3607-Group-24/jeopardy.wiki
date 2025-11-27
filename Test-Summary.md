**#1. Core Flow Test — GameFlowTest**

*Purpose:*
To verify that the *full gameplay flow* works correctly when the core components (Game, GameController, ProcessLogger, and LoaderStrategy) are combined.

*What it tests:*

* The test loads a JSON game file from src/test/resources/
* Initializes logger + game + controller
* Sets the loader to *LoadJSON* (Strategy Pattern)
* Loads the question board into the game
* Simulates entering two players using a mock Scanner ("Alice\nBob\n")
* Simulates selecting a category + value
  (game.processSelection("Variables & Data Types", 100))
* Simulates answering a question (game.processAnswer("A"))
* Verifies that the *ProcessLogger actually recorded events*

*Why it matters:*
This “integration-style” test ensures:

* Loading questions works
* Player setup works
* Question selection works
* Answer processing works
* Logging works
* The game does not crash during the normal lifecycle

This is the closest thing to testing the real game without user interaction.



---------------------------------------------------------------------------------

**#2. Loader Strategy Tests — LoadersTest**

*Purpose:*
To ensure that *all three loader strategies* (CSV, JSON, XML) correctly parse question data files.

You test three loaders:

 - LoadCSV

 - LoadJSON

 - LoadXML

*What the tests verify:*

 - Each test loads a sample file from src/test/resources
 - Converts the resource URL to a real disk path
 - Calls the correct loader strategy
 - Checks that the returned Map<String, Category>:

  *is not empty*
  *contains the expected category:* "Variables & Data Types"

Why does it matter:
These tests confirm the Strategy Pattern implementation works and each file type is parsed consistently.
If even one loader fails, the test suite would immediately flag it.

-----------------------------------------------------------------------------

**#3. Scoring Strategy Tests — ScoringTest**

*Purpose:*
To verify the *scoring strategies* behave exactly as intended.

The tests:

 - CorrectAnswer

 - WrongAnswer

*What’s tested:*

* Correct answers return *+value*
  (calculateScore(100) → 100)
* Wrong answers return *–value/2*
  (calculateScore(50) → -50)

*Why it matters:*
These tests guarantee that:

 - Game scoring is predictable
 - The Strategy Pattern is correctly implemented
 - Rules match the design specification

If incorrect scoring logic appears, your tests will catch it immediately.

-------------------------------------------------------------------------------------

 *Test Results Explained*

When **mvn clean test** was ran, we got:


Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS


This means:

All loaders worked

No CSV/JSON/XML parsing errors.

Scoring strategies worked

Both scoring calculations returned the exact expected values.

Full gameplay flow worked

The integration test successfully simulated selection, answering, player setup, and logging.

No component crashed

No NullPointerExceptions, no missing resources, no state machine errors.

The architecture is now stable

The Strategy Pattern, State Pattern, and Observer Pattern all function correctly in real conditions.





![Test](https://github.com/user-attachments/assets/052aefcd-62db-45fd-900c-321353e657b7)









