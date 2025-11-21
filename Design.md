# 2. Design
## Design Patterns Implemented

### 1. Factory Pattern
- **Class**: `FileParserFactory`
- **Purpose**: Creates appropriate file parser based on file type
- **Benefit**: Encapsulates object creation and allows easy extension

### 2. Strategy Pattern
- **Classes**: `CategoryStrategy`, `VariableStrategy`, `ControlStructureStrategy`
- **Purpose**: Different validation/scoring algorithms for different question categories
- **Benefit**: Flexible behavior selection at runtime

### 3. Singleton Pattern
- **Class**: `ProcessLog`
- **Purpose**: Single instance for centralized event logging
- **Benefit**: Consistent logging across the application

### 4. Template Method Pattern
- **Class**: `ReportGenerator`
- **Purpose**: Common report structure with format-specific implementations
- **Benefit**: Code reuse and consistent report structure

See [Design Patterns](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/jeopardyproject/Documentation/DESIGN_PATTERNS.md)
 for detailed documentation.

## SOLID Principles

All five SOLID principles are implemented:

1. **Single Responsibility Principle (SRP)**: Each class has one clear responsibility
2. **Open/Closed Principle (OCP)**: Extensions through interfaces without modification
3. **Liskov Substitution Principle (LSP)**: Implementations are interchangeable
4. **Interface Segregation Principle (ISP)**: Focused, minimal interfaces
5. **Dependency Inversion Principle (DIP)**: Dependencies on abstractions

See [SOLID Principles](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/jeopardyproject/Documentation/SOLID_PRINCIPLES.md)
 for detailed explanations.


# 3. Class Diagram
## Description:
The class diagram illustrates the structure of the application, showing how classes like GameController, Player, Question, ScoreManager, and FileLoader interact. Key relationships such as inheritance, associations, and dependencies are depicted, highlighting the design patterns implemented in the system.
[Class Diagram](https://github.com/KaveeshRamsarran/COMP3607-Group-12/blob/main/Class%20Diagram.png)- Download diagram if needed to view contents properly.
<img width="9007" height="550" alt="Class Diagram" src="https://github.com/user-attachments/assets/d83e8aff-e9f9-48e1-90de-25c1a323c590" />
# Class Diagram Explanation

This class diagram represents the structure of a **Multi-Player Jeopardy Game** in Java, demonstrating various **design patterns** for organizing the game components.

## Key Components and Their Roles:

### 1. **JeopardyApp**
- **Role**: Main controller of the game. It manages the game flow, including starting the game, setting up players, and generating reports.
- **Design Patterns**:
  - **Facade Pattern**: Simplifies interaction with the game by providing a simple interface to start and manage the game.

### 2. **Game**
- **Role**: Manages the game state, players, and questions. It controls the game logic and generates reports and logs.
- **Design Patterns**:
  - **Singleton Pattern**: Ensures only one `ProcessLog` instance exists to track all game events.
  - **Strategy Pattern**: Chooses different ways to validate answers and calculate points based on the category (e.g., `VariableStrategy` for one category, `ControlStructureStrategy` for another).
  - **Factory Pattern**: Creates file parsers (CSV, JSON, XML) based on the input file type.

### 3. **Player**
- **Role**: Represents a player, stores their name, score, and turn history.
- **Design Patterns**:
  - **Composite Pattern**: A player has a list of `TurnRecord` objects, representing their turn history.

### 4. **TurnRecord**
- **Role**: Stores details of a player's turn, including the question, answer, and score.
- **Design Patterns**:
  - **Memento Pattern**: Saves the state of a player's turn to be recorded or restored later.

### 5. **Question**
- **Role**: Represents a single question in the game with its category, value, and correct answer.
- **Design Patterns**:
  - **Prototype Pattern**: Creates copies of questions if needed.

### 6. **QuestionFactory**
- **Role**: Creates new `Question` objects.
- **Design Patterns**:
  - **Factory Pattern**: Responsible for creating `Question` objects.

### 7. **ProcessLog**
- **Role**: Logs all actions taken during the game (e.g., answering questions, updating scores).
- **Design Patterns**:
  - **Singleton Pattern**: Ensures only one instance exists for logging purposes.

### 8. **ReportGenerator**
- **Role**: Generates reports (TXT, PDF, DOCX) with the final game summary.
- **Design Patterns**:
  - **Template Method Pattern**: Defines the overall structure of the report, with specific methods to generate reports in different formats.

### 9. **FileParserFactory**
- **Role**: Decides which parser to use (CSV, JSON, XML).
- **Design Patterns**:
  - **Factory Pattern**: Creates the appropriate file parser based on the file type.

### 10. **CategoryStrategy and its implementations (VariableStrategy, ControlStructureStrategy)**
- **Role**: Provides different strategies for answering and scoring based on the category.
- **Design Patterns**:
  - **Strategy Pattern**: Encapsulates different algorithms for answering questions and calculating points.

### 11. **LogEvent**
- **Role**: Represents a single event in the game (e.g., a player answering a question).
- **Design Patterns**:
  - **Memento Pattern**: Stores the state of the game at a specific point in time.

---

## Design Patterns Summary:
- **Singleton Pattern**: Ensures only one instance of logging (`ProcessLog`).
- **Factory Pattern**: Used to create file parsers and questions dynamically.
- **Strategy Pattern**: Allows different algorithms for validating answers and calculating points.
- **Template Method Pattern**: Defines a standard structure for generating reports, with different format-specific methods.
- **Composite Pattern**: Used in `Player` to hold multiple `TurnRecord` objects.
- **Memento Pattern**: Captures the state of a player's turn or a game event for later use.

This design ensures flexibility and reusability of components while keeping the game logic and reporting separate and easy to manage.
