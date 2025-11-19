# 2. Design
## Design Patterns:

We have used three key design patterns in the development of this project:

### Factory Pattern:

Used for creating different types of questions (e.g., multiple-choice, true/false) based on the data loaded from various file formats (CSV, JSON, XML).

Justification: It helps in abstracting the logic of question creation, making the system extensible to support additional question types in the future without altering existing code.

### Observer Pattern:

Applied for dynamically updating player scores based on game actions. The ScoreManager class observes changes in the game's state and updates the score accordingly.

Justification: This pattern ensures that multiple parts of the application are notified and updated when scores change, promoting loose coupling between the gameplay and score management.

### Strategy Pattern:

Used for different question evaluation strategies. Depending on the type of question, the evaluation strategy is dynamically selected.

Justification: The Strategy pattern makes the game flexible to accommodate changes in the way questions are evaluated without modifying the core game logic.

## SOLID Principles:

### Single Responsibility Principle (SRP):

Classes are responsible for only one functionality. For example, the GameController handles the game flow, while FileLoader is only responsible for loading game data from the file.

### Open/Closed Principle (OCP):

The system is open for extension but closed for modification. New features like additional question types or new file formats can be added without altering existing code.

### Liskov Substitution Principle (LSP):

Derived classes (e.g., specific types of questions) can be substituted for their base class (Question) without affecting the functionality.

### Interface Segregation Principle (ISP):

The system defines small, specific interfaces. For instance, the Scorable interface is implemented by all classes that need to manage scores, ensuring only relevant methods are exposed to each class.

### Dependency Inversion Principle (DIP):

High-level modules (like GameController) depend on abstractions (interfaces) like QuestionLoader rather than concrete implementations (CSVLoader, JSONLoader), making it easier to switch between different data formats without affecting the main logic.

# 3. Class Diagram
## Description:
The class diagram illustrates the structure of the application, showing how classes like GameController, Player, Question, ScoreManager, and FileLoader interact. Key relationships such as inheritance, associations, and dependencies are depicted, highlighting the design patterns implemented in the system.
<img width="4778" height="600" alt="Untitled diagram-2025-11-19-210427" src="https://github.com/user-attachments/assets/f821aeec-d6bd-4190-850d-28dd9e64fe6e" />
## Explanation of the Diagram:

GameController: The central class that handles the game flow, controls turns, updates scores, and generates reports/logs.

Player: Represents each player with attributes like playerID, playerName, and score, and methods for selecting categories and answering questions.

Question: Contains attributes like category, value, questionText, and methods to evaluate answers and check correctness.

FileLoader: Responsible for loading game data from CSV, JSON, or XML files.

ScoreManager: Manages the score updates for players during the game.

ReportGenerator: Generates a game summary report at the end of the session.

ProcessMiningLogger: Logs every event during gameplay for process mining analysis.

## Key Relationships:

GameController controls the flow and interaction between Player, Question, ScoreManager, ReportGenerator, and ProcessMiningLogger.

Player interacts with Question to select and answer them, and ScoreManager to update and retrieve scores.

FileLoader loads question data into the game from different file formats.

ProcessMiningLogger logs every event and interaction in the game.