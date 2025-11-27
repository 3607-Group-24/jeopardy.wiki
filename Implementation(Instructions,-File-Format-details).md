
Implementation

This section describes how the Jeopardy game system is executed, how the project is structured, and how game data is stored and accessed.

1. Instructions for Running the System
The Jeopardy game is implemented in Java and can be executed through any standard Java development environment such as IntelliJ IDEA, Eclipse, or VS Code with the Java extension.

How to Compile and Run
1.	Open the project folder in your IDE.
2.	Ensure the src/ directory contains all game packages (commands, states, observers, models, and core).
3.	Locate and run the main entry point: Main.java
4.	The application launches in the console and begins in the GameOff state.
5.	Follow the on-screen prompts to.

Gameplay Instructions
•	Players take turns based on internal game logic.
•	To select a question, the player enters the category number and the point value.
•	After a question is displayed, the current player enters their answer.
•	The Command Pattern handles each action internally, ensuring clean separation between the UI and logic.
•	Once all questions are exhausted or the user ends the game, the final scoreboard is displayed.






2. Project Structure and Implementation Overview
The implementation follows a modular design using multiple OOP principles and design patterns. 
•	commands/ — contains individual command classes (SelectQuestionCommand, AnswerQuestionCommand, QuitGameCommand)
•	states/ — contains GameOnState, GameOffState, and PlayingState implementing the State pattern.
•	observers/ — contains Subject and Observer interfaces, as well as concrete observers like Scoreboard.
•	models/ — contains Player, Question, Category, and GameEvent classes.
•	Core/—  contains the Game, GameController and ISubject Class.
The Game class also serves as the Concrete Subject, notifying observers whenever game data changes.



3. File Format Details
The game supports loading question data from external files in three different formats, CSV, JSON, and XML. This allows flexibility in how questions are stored and makes it easy to expand the question set without changing the game code. All file types are parsed at startup, and each entry is converted into a Question object before populating the game board.





