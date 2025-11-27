
Design (Design Patterns Justification and Usage, SOLID Application)


THE COMMAND DESIGN PATTERN (DAVID CHIEMEKE)

Why was the Command Design Pattern used?
The Command design pattern was used in this project to encapsulate all the player’s actions as objects, decoupling the part of the system that invokes an action from the part that performs it. In the game, commands such as SelectQuestionCommand, AnswerQuestionCommand, and QuitGameCommand served as abstractions for player interactions. The Client creates these commands based on user input, while the Invoker executes them. The actual work is performed by the receiver, the Game class. This structure allows the system to handle actions uniformly.


<img width="3488" height="3949" alt="Command Pattern for Jeopardy Game Final Draft" src="https://github.com/user-attachments/assets/bf5235b0-3f89-4c2e-834c-d8837aaed6cb" />



THE STATE DESIGN PATTERN (DAVID CHIEMEKE)

We used the State pattern to manage the game’s different modes and ensure valid actions depending on the current phase. By representing states like GameOnState, GameOffState, and PlayingState, the pattern ensures that only appropriate commands (selecting a question, answering, and ending the game) are allowed in each state, keeping the Game class clean by delegating state-specific behavior to separate classes.

 
![alt](url)
<img width="3075" height="1736" alt="UML Class for State Design Pattern" src="https://github.com/user-attachments/assets/00fc369c-2f51-49ca-bab9-6f4d366ee784" />







THE STRATEGY DESIGN PATTERN (DAVID WILLIAMS)

The strategy design pattern allows the game to load data from any file format without changing the Game class, and it will enable the game to apply different scoring rules without changing the Player or Game class.

 
![alt](url)

![DW Strategy Pattern](https://github.com/user-attachments/assets/d276f4f0-4f48-4f1a-ba9e-60305b144c7e)











THE OBSERVER DESIGN PATTERN (Sheran Maithland)
We used the Observer pattern to keep the game’s data and displays synchronized. By treating the Game or Score Board as the subject and components like the scoreboard or UI as observers, any change in scores, question availability, or player turns automatically triggers updates, ensuring all players and displays reflect the current game state without tightly coupling the logic to the output.

 
<img width="2100" height="1403" alt="UML Observer Design Pattern FINAL" src="https://github.com/user-attachments/assets/d99cd1c6-aa0e-4eb5-82c9-5f69446598aa" />








FINAL UML DIAGRAM

 


![Integrated Design Pattern Diagrams(Strategy, Observer, Command, Template)](https://github.com/user-attachments/assets/e7ab6194-3b8a-4282-9b84-e8512d272e16)












