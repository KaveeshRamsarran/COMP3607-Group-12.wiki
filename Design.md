# 2. Design
## Design Patterns Implemented
### 1. Factory Pattern
Class: FileParserFactory
Purpose: Creates appropriate file parser based on file type
Benefit: Encapsulates object creation and allows easy extension
### 2. Strategy Pattern
Classes: CategoryStrategy, VariableStrategy, ControlStructureStrategy
Purpose: Different validation/scoring algorithms for different question categories
Benefit: Flexible behavior selection at runtime
### 3. Singleton Pattern
Class: ProcessLog
Purpose: Single instance for centralized event logging
Benefit: Consistent logging across the application
### 4. Template Method Pattern
Class: ReportGenerator
Purpose: Common report structure with format-specific implementations
Benefit: Code reuse and consistent report structure

See [DESIGN_PATTERNS.md](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/DESIGN_PATTERNS.md) for detailed documentation.

## SOLID Principles
All five SOLID principles are implemented:

### Single Responsibility Principle (SRP): Each class has one clear responsibility
### Open/Closed Principle (OCP): Extensions through interfaces without modification
### Liskov Substitution Principle (LSP): Implementations are interchangeable
### Interface Segregation Principle (ISP): Focused, minimal interfaces
### Dependency Inversion Principle (DIP): Dependencies on abstractions
See [SOLID_PRINCIPLES.md](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/SOLID_PRINCIPLES.md) for detailed explanations.

# 3. Class Diagram
## Description:
The class diagram illustrates the structure of the application, showing how classes like GameController, Player, Question, ScoreManager, and FileLoader interact. Key relationships such as inheritance, associations, and dependencies are depicted, highlighting the design patterns implemented in the system.
[Class Diagram](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/Class%20Diagram.png)
<img width="9007" height="550" alt="Class Diagram" src="https://github.com/user-attachments/assets/d83e8aff-e9f9-48e1-90de-25c1a323c590" />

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